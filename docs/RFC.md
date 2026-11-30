# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **RFC** | Sistema de Webhooks de Notificação de Pedidos (Outbound Webhooks) |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em revisão (proposta consolidada pós-alinhamento para revisão técnica) |
| **Data** | 2026-11-30 |
| **Revisores** | Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. de Segurança), Marcos (Product Manager) |
| **Documentos relacionados** | [PRD](./PRD.md) · [FDD](./FDD.md) · [ADRs](./adrs/) |

---

## 1. Resumo executivo (TL;DR)

Propomos implementar notificações assíncronas de saída (*outbound webhooks*) para mudanças de status de pedidos no `order-management-api` sem introduzir novos componentes de infraestrutura. A solução adota o padrão **Transactional Outbox no MySQL 8.0 existente**: a transição de status em `OrderService.changeStatus` grava um *snapshot* enxuto do evento na tabela `webhook_outbox` dentro da mesma transação SQL que atualiza o pedido, o histórico e o estoque.

Um **worker em processo Node.js separado** (`src/worker.ts`) consome a *outbox* por *polling* a cada **2 segundos**, garantindo latência abaixo do limite de **10 segundos** exigido pelos clientes B2B. A entrega segue semântica **`at-least-once`** com deduplicação via `X-Event-Id`, assinatura **HMAC-SHA256** com *secret* única por endpoint (rotação com *grace period* de **24 horas**), timeout HTTP de **10 segundos**, até **5 retentativas** com *backoff* exponencial (`1m/5m/30m/2h/12h`), **Dead Letter Queue (DLQ)** em tabela separada com *replay* manual restrito à role `ADMIN` e reuso integral dos padrões do repositório. A estimativa de entrega é de **3 sprints**, incluindo **2 dias úteis** de revisão de segurança antes do deploy.

---

## 2. Contexto e problema

Três clientes B2B (**Atlas Comercial**, **MaxDistribuição** e **Nova Cargo**) solicitaram notificações em tempo real (definido como latência **< 10 segundos**) para mudanças de status de pedidos. Hoje eles dependem de *polling* periódico em `GET /api/v1/orders`, tornando a integração lenta e custosa. A Atlas Comercial sinalizou risco de migração para concorrente caso a capacidade não seja entregue até o fim de novembro / fim do trimestre.

O OMS (`src/modules/orders/order.service.ts`) não possui mecanismos de eventos, filas ou notificações externas. Além disso, `OrderService.changeStatus` já executa uma transação SQL pesada (atualiza `orders`, grava `order_status_history` e debita/repõe `stockQuantity` em `products`). Como o time de engenharia é pequeno, a arquitetura precisa garantir atomicidade e isolamento de falhas de rede sem exigir infraestrutura distribuída complexa.

---

## 3. Proposta técnica

```mermaid
flowchart LR
    API["API OMS (OrderService.changeStatus)"] -->|"Mesma transação SQL (tx)"| DB["MySQL 8.0 (orders, history, webhook_outbox)"]
    DB -->|"Polling a cada 2s (batches)"| WRK["Worker Separado (src/worker.ts)"]
    WRK -->|"POST HTTPS (HMAC-SHA256 + X-Event-Id)"| EXT["Receptor HTTPS do Cliente B2B"]
    WRK -->|"Após 5 falhas (1m..12h)"| DLQ["Tabela webhook_dead_letter"]
    ADM["Admin (POST .../replay)"] -->|"Reenfileira + auditoria"| DB
```

A solução se estrutura em cinco pilares arquiteturais (o detalhamento de contratos HTTP, DDL, payloads e matriz de erros `WEBHOOK_*` encontra-se no [FDD](./FDD.md)):

- **`RFC-PROP-01` — Captura atômica via Transactional Outbox no MySQL**: Dentro da transação de `OrderService.changeStatus`, uma função pura (`publishWebhookEvent(tx, order, fromStatus, toStatus)`) verifica os webhooks ativos do `customerId` inscritos no `toStatus` e grava, com chave UUID, um *snapshot* imutável do payload enxuto (sem `items`) em `webhook_outbox`. Se a inserção falhar, toda a transição sofre *rollback*.
- **`RFC-PROP-02` — Processamento assíncrono em Worker isolado**: Novo entrypoint `src/worker.ts` (script `npm run worker`) rodando em processo Node.js independente da API HTTP (`src/server.ts`), com instância própria de `PrismaClient` sobre a mesma `DATABASE_URL`. O *worker* consulta lotes pequenos de eventos pendentes a cada **2 segundos** usando índices em `status` e `created_at`, operando inicialmente em modo *single-worker* (ordenação implícita por `order_id`, sem garantia global).
- **`RFC-PROP-03` — Semântica de entrega, resiliência e DLQ**: Entrega **`at-least-once`** identificada por `X-Event-Id` (UUID gerado na inserção). Cada disparo HTTP aplica timeout de **10 segundos**; falhas acionam até **5 tentativas** com *backoff* exponencial (`1m`, `5m`, `30m`, `2h`, `12h`, cobrindo ~15h). Falhas permanentes são movidas para a tabela separada `webhook_dead_letter`, com *replay* manual via endpoint `ADMIN` auditado em log.
- **`RFC-PROP-04` — Modelo de segurança e integridade**: Payload JSON assinado com **HMAC-SHA256** (`X-Signature`) usando *secret* única por endpoint gerada na criação, com suporte a rotação e janela de convivência (*grace period*) de **24 horas**. Cadastro exige URL **HTTPS** (validação Zod), payload máximo de **64KB** (falha explícita sem truncamento) e headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`.
- **`RFC-PROP-05` — Encaixe na arquitetura existente do OMS**: Criação do módulo `src/modules/webhooks/` sob `/api/v1` (CRUD autenticado via JWT com `customerId` explícito, rotação de *secret*, histórico das últimas 100 entregas e rota `ADMIN` de replay com `requireRole('ADMIN')`), reutilizando `AppError` (códigos `WEBHOOK_*`), `errorMiddleware`, validação Zod e logger Pino.

---

## 4. Alternativas consideradas

| ID | Alternativa Considerada | Motivo e Trade-off que Levou ao Descarte |
| --- | --- | --- |
| `RFC-ALT-01` | **Disparo HTTP síncrono dentro de `OrderService.changeStatus`** | Descartada porque receptores lentos travariam transações de pedidos e estoque de outros clientes, além de criar dilema de consistência (não é aceitável dar *rollback* em pedido pago por falha de rede externa). |
| `RFC-ALT-02` | **Broker / fila externa com Redis Streams** | Descartada por *overengineering* para um time pequeno: exigiria provisionar e operar nova infraestrutura (Redis Cluster) além de coordenar escrita dupla entre MySQL e fila. |
| `RFC-ALT-03` | **Triggers no MySQL para disparo reativo do worker** | Descartada porque o MySQL não possui `LISTEN/NOTIFY` nativo como o PostgreSQL; acionar processo externo via trigger exigiria artifícios frágeis (escrita em arquivo ou chamada HTTP), enquanto *polling* de 2s atende ao requisito `< 10s`. |
| `RFC-ALT-04` | **Política de 3 tentativas ou retry indefinido** | 3 tentativas foram descartadas por esgotarem em ~30 minutos (clientes já tiveram manutenções planejadas de 2h). Retry indefinido foi descartado por acumular eventos eternamente se um receptor deixar de existir. |
| `RFC-ALT-05` | **Semântica `exactly-once` e montagem tardia do payload com `items`** | `exactly-once` foi descartada pela alta complexidade de coordenação bilateral (optou-se por `at-least-once` + `X-Event-Id`, padrão Stripe/GitHub). Montagem tardia com `items` foi descartada para evitar payloads inflados e divergência caso o pedido mude após o evento. |

---

## 5. Questões em aberto

Os pontos abaixo foram levantados na reunião (ou identificados no cruzamento com o código atual) e permanecem abertos para fases futuras ou validação final:

- **`RFC-OPEN-01` — Rate limiting de saída por cliente**: Caso um cliente receba rajadas (ex.: 50 pedidos mudando de status em 1 minuto), não haverá *throttling* no lançamento. Decidiu-se observar o comportamento em produção e implementar se virar problema.
- **`RFC-OPEN-02` — Política de arquivamento/expurgo da `webhook_outbox`**: Foi citado o arquivamento de linhas entregues após ~30 dias, porém ficou explicitamente fora desta fase. Precisa ser endereçado antes de crescimento prolongado da tabela.
- **`RFC-OPEN-03` — Escala multi-worker e ordenação sob paralelismo**: Caso o volume futuro exija múltiplos *workers*, será necessário particionar por `order_id` ou aplicar *lock* pessimista para preservar ordenação por pedido.
- **`RFC-OPEN-04` — Notificação/fallback por e-mail em falhas consecutivas**: Alertar o cliente por e-mail após falhas seguidas (ex.: 3 falhas) foi adiado para a próxima fase, após medição de impacto.
- **`RFC-OPEN-05` — Endurecimento de RBAC no CRUD e evento na criação do pedido**: O CRUD aceita qualquer usuário autenticado (`ADMIN`/`OPERATOR`) no lançamento, podendo exigir restrição granular futura. Adicionalmente, no código atual (`src/modules/orders/order.service.ts`), `OrderService.create` cria pedidos em `PENDING` fora de `changeStatus`; o escopo acordado cobre transições em `changeStatus`, ficando a eventual emissão na criação inicial para confirmação na revisão.

---

## 6. Impacto e riscos

- **`RFC-IMP-01` — Impacto no MySQL e na transação de pedidos**: `OrderService.changeStatus` passa a consultar assinaturas de webhook e inserir na `webhook_outbox` dentro da transação crítica, somado ao *polling* a cada 2s. **Mitigação**: filtragem na inserção, payload compacto sem `items`, leitura em *batches* pequenos sobre índices `(status, created_at)` e isolamento de falhas na `webhook_dead_letter`.
- **`RFC-IMP-02` — Operação de novo processo em produção (`src/worker.ts`)**: Exige gerenciar ciclo de vida, saúde e *graceful shutdown* de um segundo processo Node.js paralelamente à API (`src/server.ts`), com seu próprio `PrismaClient`. **Mitigação**: reuso de `createPrismaClient()` (`src/config/database.ts`) e isolamento total de falhas entre API e entregas externas.
- **`RFC-IMP-03` — Segurança de secrets e sanitização de logs**: Vazamento de *secrets* comprometeria autenticidade dos webhooks; além disso, a lista `redactPaths` do Pino em `src/shared/logger/index.ts` atualmente protege `password`, `token` e `authorization`, mas ainda não inclui `secret` ou cabeçalhos de assinatura. **Mitigação**: *secret* única por endpoint, *grace period* de 24h na rotação, ampliação do `redact` no Pino e reserva obrigatória de **2 dias úteis** de revisão pela Sofia antes do deploy.
- **`RFC-IMP-04` — Responsabilidade de idempotência e ordenação nos clientes**: Como a garantia é `at-least-once` e não há *ordering* global garantido fora do modo *single-worker*, receptores precisam deduplicar por `X-Event-Id`. **Mitigação**: destaque explícito na documentação do portal de desenvolvedor conduzida por Marcos.

---

## 7. Decisões relacionadas

Cada decisão arquitetural fechada na reunião está formalizada individualmente nos ADRs abaixo:

| ADR | Decisão Formalizada | Relação com esta RFC |
| --- | --- | --- |
| [ADR-001](./adrs/ADR-001-outbox-no-mysql.md) | Padrão Transactional Outbox no MySQL | Sustenta `RFC-PROP-01` e descarta `RFC-ALT-01` e `RFC-ALT-02` |
| [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2s | Sustenta `RFC-PROP-02` e descarta `RFC-ALT-03` |
| [ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Retry com backoff exponencial (5x) e DLQ separada | Sustenta `RFC-PROP-03` e descarta `RFC-ALT-04` |
| [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md) | Autenticação HMAC-SHA256 com secret por endpoint e rotação 24h | Sustenta `RFC-PROP-04` e mitiga `RFC-IMP-03` |
| [ADR-005](./adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia at-least-once com deduplicação via `X-Event-Id` | Sustenta `RFC-PROP-03`, descarta `RFC-ALT-05` e endereça `RFC-IMP-04` |
| [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes do OMS | Sustenta `RFC-PROP-05` e integra-se a `src/` |
