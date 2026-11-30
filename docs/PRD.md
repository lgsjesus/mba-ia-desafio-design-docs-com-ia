# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Feature** | Sistema de Webhooks de Notificação de Pedidos (Outbound Webhooks) |
| **Produto / Sistema** | Order Management System — `order-management-api` |
| **Origem** | Reunião técnica de alinhamento (`TRANSCRICAO.md`, ~55 min) |
| **Participantes / Stakeholders** | Marcos (PM), Larissa (Tech Lead), Bruno (Eng. Pleno — Pedidos), Diego (Eng. Sênior — Plataforma), Sofia (Eng. de Segurança) |
| **Prazo Estimado** | 3 sprints (incluindo 2 dias úteis de revisão de segurança antes do deploy), visando entrega até o fim de novembro / fim do trimestre |
| **Status** | Aprovado em reunião para detalhamento técnico e execução |

---

## 1. Resumo e contexto da feature

O **Order Management System (`order-management-api`)** é uma API REST em produção construída com Node.js (≥ 20), TypeScript, Express, Prisma ORM e MySQL 8.0, organizada nos módulos `auth`, `users`, `customers`, `products` e `orders` (`src/modules/`). Atualmente, a aplicação controla todo o ciclo de vida de pedidos com máquina de estados validada (`src/modules/orders/order.status.ts`), controle transacional de estoque e auditoria de histórico em `order_status_history`, mas **não possui nenhum mecanismo de notificação externa, eventos, filas ou webhooks**.

A feature **Sistema de Webhooks de Notificação de Pedidos** preenche essa lacuna introduzindo notificações assíncronas de saída (*outbound webhooks*) sempre que o status de um pedido for alterado. A solução foi desenhada em conjunto por Produto, Engenharia de Pedidos, Plataforma e Segurança para operar sobre a infraestrutura MySQL já existente, utilizando o padrão *Transactional Outbox*, um *worker* em processo Node.js separado em *polling*, política de retentativas com *Dead Letter Queue* (DLQ) e autenticação por assinatura HMAC-SHA256.

O prazo estimado pelo time de engenharia é de **3 sprints**, já contemplando **2 dias úteis** reservados ao final para revisão de segurança antes da entrada em produção, atendendo à meta comercial de entregar até o fim de novembro / fim do trimestre.

---

## 2. Problema e motivação

### Problema atual
Três clientes B2B estratégicos — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente receber notificações em tempo real quando o status de seus pedidos muda na plataforma. Hoje, para acompanhar atualizações, esses clientes realizam *polling* periódico no endpoint `GET /api/v1/orders`, o que gera:
- **Integração lenta e custosa** para os sistemas dos clientes;
- **Dependência de checagens frequentes** ou atualizações manuais para detectar mudanças de estado nos pedidos.

### Motivação de negócio
A **Atlas Comercial** sinalizou que, caso a capacidade de notificação em tempo real não seja entregue até o fim do trimestre (fim de novembro), poderá **migrar para um concorrente**. A entrega é, portanto, crítica para retenção de receita B2B e para atender à demanda formal dos três clientes.

### Restrição técnica que impede abordagem trivial
No código atual (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`), a transição de status de um pedido já executa uma transação SQL crítica que:
1. Atualiza a tabela `orders`;
2. Registra a auditoria em `order_status_history`;
3. Debita ou repõe `stockQuantity` na tabela `products`.

Executar chamadas HTTP externas de forma síncrona dentro dessa transação faria com que clientes lentos travassem mudanças de status na plataforma e criaria dilemas insolúveis de consistência em caso de indisponibilidade do receptor (impossibilidade de dar *rollback* na mudança de status do pedido porque uma notificação externa falhou).

---

## 3. Público-alvo e cenários de uso

### Perfis e atores envolvidos

1. **Clientes B2B integradores** (*Atlas Comercial*, *MaxDistribuição*, *Nova Cargo*):
   - Sistemas externos que expõem endpoints HTTPS para receber notificações de mudança de status de pedidos, validam a autenticidade via assinatura HMAC-SHA256 e garantem idempotência usando o identificador único do evento.
2. **Usuários autenticados da API do OMS (`OPERATOR` e `ADMIN`)**:
   - Operadores e usuários que representam os clientes na plataforma. Conforme `src/middlewares/auth.middleware.ts`, o token JWT atual autentica o usuário operador (`id`, `email`, `role`) e não carrega `customerId` implícito; por isso, operações de gestão de webhooks informam explicitamente o `customerId` alvo.
3. **Administradores do OMS (`ADMIN`)**:
   - Responsáveis operacionais com permissão elevada (`requireRole('ADMIN')`) para acionar o reprocessamento manual (*replay*) de eventos que falharam permanentemente e foram movidos para a DLQ, com registro de auditoria.

### Cenários de uso

1. **Cadastro e configuração de webhook com filtro de eventos**:
   - Um usuário autenticado cadastra uma URL HTTPS para determinado cliente (`customerId`), selecionando apenas os status de interesse (por exemplo, `SHIPPED` e `DELIVERED`). A API gera e retorna uma *secret* exclusiva para aquele endpoint.
2. **Notificação automática de mudança de status**:
   - Um pedido do cliente sofre transição de status (ex.: `PAID` → `PROCESSING` ou `SHIPPED`) via `PATCH /api/v1/orders/:id/status`. Se o cliente possuir webhook ativo interessado no novo status, o evento é enfileirado na mesma transação e entregue pelo *worker* em menos de 10 segundos com payload enxuto e assinatura HMAC. Caso o cliente deseje os itens do pedido, consulta `GET /api/v1/orders/:id`.
3. **Absorção de indisponibilidade do receptor**:
   - O servidor de um cliente passa por uma janela de manutenção planejada de 2 horas. O *worker* detecta falhas/timeouts (10s) e aplica retentativas com *backoff* exponencial (`1m`, `5m`, `30m`, `2h`, `12h`), conseguindo entregar o evento assim que o cliente volta ao ar sem intervenção manual.
4. **Rotação segura após vazamento de secret**:
   - Um cliente identifica que a *secret* de um endpoint vazou em logs da própria aplicação. Ele solicita a rotação da *secret* via API e tem uma janela de convivência (*grace period*) de **24 horas** em que tanto a *secret* antiga quanto a nova permanecem válidas, permitindo atualizar seus sistemas sem interromper o recebimento de eventos.
5. **Diagnóstico de entregas e replay manual de DLQ**:
   - O cliente consulta o histórico das últimas 100 entregas de seu webhook (`GET /api/v1/webhooks/:id/deliveries`) para inspecionar sucessos, falhas, payloads, respostas e tempos de resposta. Se um evento esgotar as 5 tentativas e cair na DLQ, após a normalização do receptor, um usuário `ADMIN` aciona o replay manual (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`), ficando a ação registrada em log de auditoria.

---

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta Quantitativa / Critério Verificável |
| --- | --- | --- | --- |
| `PRD-OBJ-01` | Entregar notificações em "tempo real" aceitável pelos clientes B2B | Latência ponta a ponta entre commit da mudança de status e disparo do webhook (em condições normais) | **< 10 segundos** (atendido com folga pelo *polling* de **2 segundos** do *worker*) |
| `PRD-OBJ-02` | Evitar churn comercial e atender aos clientes solicitantes | Prazo de entrega da feature em produção | **≤ 3 sprints** (entrega até o fim de novembro / fim do trimestre, incluindo 2 dias úteis de revisão de segurança), cobrindo Atlas Comercial, MaxDistribuição e Nova Cargo |
| `PRD-OBJ-03` | Eliminar a dependência de *polling* dos clientes na API de pedidos | Disponibilidade de push outbound por mudança de status | Clientes notificados automaticamente em `order.status_changed`, substituindo consultas periódicas em `GET /api/v1/orders` |
| `PRD-OBJ-04` | Garantir resiliência a indisponibilidades temporárias sem perder eventos | Janela de cobertura de retentativas e retenção de falhas | **5 tentativas** com *backoff* exponencial cobrindo **~15 horas** (`1m`, `5m`, `30m`, `2h`, `12h`) + **100% das falhas permanentes** preservadas em DLQ para replay |
| `PRD-OBJ-05` | Preservar desempenho e consistência do fluxo de pedidos | Bloqueio síncrono e atomicidade na transação de `OrderService.changeStatus` | **0 chamadas HTTP síncronas** na transação de pedidos e **100% de atomicidade** (commit ou rollback conjunto entre pedido, histórico, estoque e outbox) |

---

## 5. Escopo (incluso e fora de escopo)

### Incluso no escopo
- Notificações **outbound** (do OMS para endpoints HTTPS dos clientes) disparadas em mudanças de status de pedidos (`OrderService.changeStatus`).
- Persistência transacional de eventos em tabela *outbox* no MySQL (`webhook_outbox`) com **snapshot** do payload no momento da transição de status e chaves UUID.
- *Worker* em processo Node.js separado (`src/worker.ts` / `npm run worker`), com instância própria de `PrismaClient` e *polling* a cada **2 segundos**.
- API autenticada de gerenciamento de webhooks (cadastro, listagem por cliente, edição, remoção e rotação de *secret*), com filtro de lista de `OrderStatus` avaliado na inserção na *outbox*.
- Segurança de entrega: assinatura **HMAC-SHA256** (`X-Signature`) com *secret* única por endpoint, rotação com *grace period* de **24 horas**, obrigatoriedade de **HTTPS** e limite máximo de payload de **64KB**.
- Garantia de entrega **`at-least-once`** com identificador único `X-Event-Id` (UUID) para deduplicação no cliente e headers padrão (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type: application/json`).
- Resiliência: timeout HTTP de **10 segundos**, **5 tentativas** com *backoff* exponencial (`1m`, `5m`, `30m`, `2h`, `12h`), persistência em tabela separada de DLQ (`webhook_dead_letter`) e endpoint `ADMIN` auditado para *replay* manual.
- Consulta de histórico das **últimas 100 entregas** por webhook (`GET /api/v1/webhooks/:id/deliveries`).
- Documentação de integração para os clientes no portal de desenvolvedor (a cargo do PM).

### Fora de escopo

| ID | Item Fora de Escopo | Classificação na Reunião | Justificativa / Origem |
| --- | --- | --- | --- |
| `PRD-OOS-01` | **Inbound webhooks** (receber webhooks enviados pelos clientes para o OMS) | Descartado | Escopo definido exclusivamente como *outbound* (do OMS para os clientes) (`[09:02]–[09:03] Marcos e Sofia`). |
| `PRD-OOS-02` | **Alerta ou fallback por e-mail** quando o webhook do cliente falha consecutivamente (ex.: 3 falhas seguidas) | Adiado (próxima fase) | Explicitamente excluído desta fase; será avaliado apenas após medir o impacto da entrega inicial (`[09:37]–[09:38] Larissa e Marcos`). |
| `PRD-OOS-03` | **Dashboard / painel visual** para clientes configurarem e acompanharem webhooks | Fora de escopo | Entrega restrita aos endpoints da API; painel visual é projeto separado do time de frontend (`[09:39]–[09:40] Larissa`). |
| `PRD-OOS-04` | **Rate limiting de saída** para entregas a um mesmo cliente | Adiado / Em aberto | Definido como "observar em produção e decidir depois" caso se torne problema (`[09:38]–[09:39] Diego e Larissa`). |
| `PRD-OOS-05` | **Arquivamento / expurgo automático da outbox** (ex.: remoção de linhas entregues após 30 dias) | Fora de escopo desta fase | Mencionado como necessidade futura de manutenção, explicitamente fora do escopo desta feature (`[09:08] Diego`). |
| `PRD-OOS-06` | **Escala multi-worker, ordenação global garantida e entrega `exactly-once`** | Adiados / Descartados | Nesta fase o sistema opera com *single-worker* (ordering implícito apenas por `order_id`, sem ordering global) e garantia `at-least-once` (`[09:12]–[09:13]`, `[09:24]–[09:26] Diego e Larissa`). |
| `PRD-OOS-07` | **Endurecimento de permissões (RBAC granular)** no CRUD de webhooks | Adiado | CRUD de configuração aceita qualquer role autenticada (`ADMIN` ou `OPERATOR`) nesta fase, podendo ser endurecido no futuro (`[09:36]–[09:37] Sofia`). |
| `PRD-OOS-08` | **Lista de itens do pedido (`items`) no payload do webhook** | Descartado | Payload mantido enxuto; caso precise dos itens, o cliente consulta `GET /api/v1/orders/:id` (`[09:43]–[09:44] Diego e Bruno`). |

---

## 6. Requisitos funcionais

| ID | Requisito Funcional | Descrição |
| --- | --- | --- |
| `PRD-FR-01` | **Cadastro de webhook** | Permitir que um usuário autenticado cadastre um endpoint de webhook (`POST`) informando `customerId` explícito, URL HTTPS válida, lista de status de pedido (`OrderStatus`) a monitorar e estado ativo. A plataforma deve gerar automaticamente uma *secret* única e retorná-la na criação. |
| `PRD-FR-02` | **Gestão (CRUD) de webhooks por cliente** | Permitir listar os webhooks de um cliente (`GET` por `customerId`), editar URL, status monitorados ou estado ativo (`PATCH`) e remover webhooks (`DELETE`), acessível a qualquer usuário autenticado via JWT válido. |
| `PRD-FR-03` | **Filtragem de eventos na inserção** | Ao ocorrer mudança de status de um pedido, o sistema deve verificar os webhooks ativos do `customerId` do pedido e filtrar pelos status assinados **no momento da inserção na outbox**. Caso nenhum webhook ativo deseje o `toStatus`, nenhuma linha deve ser inserida na outbox. |
| `PRD-FR-04` | **Registro atômico na outbox via `changeStatus`** | A gravação do evento na `webhook_outbox` deve ocorrer dentro da mesma transação SQL de `OrderService.changeStatus`, por meio de função dedicada que recebe o cliente transacional (`tx`). Em caso de falha na inserção da outbox, toda a transição de status deve sofrer *rollback*. |
| `PRD-FR-05` | **Snapshot imutável do payload** | O payload JSON deve ser montado e persistido como *snapshot* no momento da inserção na outbox, preservando o estado da transição mesmo se o pedido mudar posteriormente. Deve conter: `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents` (sem `items`). |
| `PRD-FR-06` | **Envio assíncrono com headers padronizados** | O *worker* separado deve ler eventos pendentes em *polling* de 2 segundos e enviar `POST` HTTP com `Content-Type: application/json` e os headers `X-Event-Id` (UUID do evento), `X-Signature` (HMAC), `X-Timestamp` (timestamp do envio) e `X-Webhook-Id` (ID do endpoint de webhook). |
| `PRD-FR-07` | **Assinatura HMAC-SHA256 por endpoint** | Cada requisição de entrega deve ser assinada com **HMAC-SHA256** sobre o corpo do request usando a *secret* exclusiva do endpoint de destino, permitindo ao receptor validar autenticidade e integridade. |
| `PRD-FR-08` | **Rotação de secret com grace period de 24h** | Disponibilizar endpoint para o cliente solicitar uma nova *secret* para seu webhook. Após a rotação, a *secret* antiga deve permanecer válida em paralelo por **24 horas** para migração dos sistemas do cliente, expirando após esse período. |
| `PRD-FR-09` | **Política de retry com backoff exponencial** | Em caso de falha na entrega (erro HTTP/rede ou timeout de 10s), o *worker* deve agendar retentativas automáticas até o teto de **5 tentativas**, seguindo os intervalos `1m`, `5m`, `30m`, `2h` e `12h` (total aproximado de 15 horas). |
| `PRD-FR-10` | **Movimentação para Dead Letter Queue (DLQ)** | Esgotadas as 5 tentativas sem sucesso, o evento deve ser considerado falha permanente e movido para uma tabela separada `webhook_dead_letter`, registrando payload, motivo da falha e timestamp. |
| `PRD-FR-11` | **Replay manual de DLQ restrito a `ADMIN`** | Disponibilizar `POST /api/v1/admin/webhooks/dead-letter/:id/replay` restrito à role `ADMIN` (`requireRole('ADMIN')`), que recoloca o evento na `webhook_outbox` como pendente e registra em log de auditoria quem acionou o reprocessamento. |
| `PRD-FR-12` | **Histórico de entregas do webhook** | Disponibilizar `GET /api/v1/webhooks/:id/deliveries` retornando as **últimas 100 entregas** do webhook, incluindo status (sucesso/falha), payload, resposta recebida e tempo de resposta. |

---

## 7. Requisitos não funcionais

| ID | Categoria | Requisito Não Funcional |
| --- | --- | --- |
| `PRD-NFR-01` | **Latência** | Entregar notificações em **menos de 10 segundos** em condições normais, com intervalo de *polling* do *worker* de **2 segundos** (latência mínima no pior caso de 2s para detecção). |
| `PRD-NFR-02` | **Timeout de saída** | Toda tentativa de disparo HTTP pelo *worker* deve aplicar timeout de **10 segundos**; respostas além desse limite devem ser tratadas como falha e encaminhadas para retry. |
| `PRD-NFR-03` | **Segurança de transporte** | Somente URLs **HTTPS** (TLS obrigatório) devem ser aceitas no cadastro/edição de webhooks; URLs `http://` devem ser rejeitadas com erro de validação no schema Zod. |
| `PRD-NFR-04` | **Limite de tamanho de payload** | O payload de saída possui limite máximo de **64KB**. Caso um evento exceda 64KB, o sistema deve falhar explicitamente com erro, sem truncar o conteúdo. |
| `PRD-NFR-05` | **Isolamento e disponibilidade do worker** | O *worker* deve executar em **processo Node.js separado** da API HTTP (`src/worker.ts` / `npm run worker`), com instância própria de `PrismaClient` conectada à mesma `DATABASE_URL`, impedindo que reinícios da API interrompam o processamento e mantendo a transação de pedidos livre de bloqueios de rede. |
| `PRD-NFR-06` | **Semântica de entrega e ordenação** | Garantia **`at-least-once`** (clientes devem deduplicar via `X-Event-Id`). Ordenação de eventos é garantida apenas de forma implícita por `order_id` enquanto houver um único *worker* (*single-worker*), sem garantia de ordenação global. |
| `PRD-NFR-07` | **Padronização arquitetural e logs** | O novo módulo deve seguir integralmente os padrões do repositório: pasta `src/modules/webhooks/`, identificadores UUID (`Char(36)`), validação Zod (`validate.middleware.ts`), hierarquia `AppError` com códigos no padrão `WEBHOOK_*` (`error.middleware.ts`), `requireRole('ADMIN')` (`auth.middleware.ts`) e logging estruturado com **Pino** (`src/shared/logger/index.ts`), garantindo que *secrets* não vazem em logs. |
| `PRD-NFR-08` | **Desempenho de consulta na outbox** | A tabela `webhook_outbox` deve possuir índices no campo de status (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at`, com leitura pelo *worker* em lotes (*batches*) pequenos apenas dos eventos pendentes mais antigos. |

---

## 8. Decisões e trade-offs principais

As decisões técnicas abaixo foram fechadas na reunião e serão aprofundadas nos ADRs (`docs/adrs/`) e consolidadas no RFC (`docs/RFC.md`):

| ID | Decisão Tomada | Alternativas Descartadas | Trade-off Assumido |
| --- | --- | --- | --- |
| `PRD-DEC-01` | **Transactional Outbox no MySQL existente** | Chamada HTTP síncrona no `changeStatus`; introdução de Redis Streams | Evita infraestrutura nova e complexidade operacional para um time pequeno, garantindo atomicidade SQL; em troca, exige modelagem e manutenção da tabela *outbox* no MySQL. |
| `PRD-DEC-02` | **Worker em processo Node.js separado com polling de 2s** | Worker no mesmo processo da API; *triggers* de banco MySQL | Garante isolamento de falhas/reinícios e atende ao requisito de < 10s sem artifícios no MySQL (que não tem `LISTEN/NOTIFY`); em troca, impõe piso de até 2s de latência e requer gerenciar um segundo processo. |
| `PRD-DEC-03` | **Retry 5x (`1m/5m/30m/2h/12h`) + DLQ em tabela separada** | 3 tentativas; retry indefinido; marcar falha apenas na *outbox* | Cobre indisponibilidades planejadas (~15h) sem eventos presos eternamente e mantém a leitura da *outbox* limpa; em troca, exige endpoint `ADMIN` para replay manual da DLQ. |
| `PRD-DEC-04` | **HMAC-SHA256 com secret única por endpoint e rotação 24h** | Secret global da plataforma; rotação imediata sem período de graça | Isola o impacto de vazamento por endpoint e permite migração sem *downtime* para o cliente; em troca, aumenta a complexidade de verificação/armazenamento durante a janela de 24h. |
| `PRD-DEC-05` | **Entrega `at-least-once` com `X-Event-Id`** | Garantia `exactly-once` | Alinha-se ao padrão de mercado (Stripe, GitHub) sem coordenação distribuída complexa nos dois lados; em troca, transfere ao cliente a responsabilidade de deduplicar pelo `X-Event-Id`. |
| `PRD-DEC-06` | **Snapshot de payload enxuto e reuso estrito dos padrões do OMS** | Montar payload no envio; incluir `items`; criar nova camada de erro/log | Preserva o estado histórico exato da transição, reduz tamanho do payload e acelera entrega reaproveitando `AppError`, Pino, Zod, Prisma e `requireRole`; em troca, o cliente precisa chamar `GET /api/v1/orders/:id` se precisar dos itens. |

---

## 9. Dependências

### Dependências técnicas internas (repositório existente)
- **`PRD-DEP-01` — Módulo de Pedidos (`src/modules/orders/`)**: extensão transacional de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) respeitando a máquina de estados em `src/modules/orders/order.status.ts`.
- **`PRD-DEP-02` — Infraestrutura de Banco e ORM (`prisma/schema.prisma`, `src/config/database.ts`)**: criação das novas tabelas no MySQL 8.0 via migrações Prisma e reuso de `createPrismaClient()` para a conexão independente do *worker*.
- **`PRD-DEP-03` — Infraestrutura compartilhada da API (`src/middlewares/`, `src/shared/`, `src/app.ts`, `src/routes/index.ts`)**: reuso de `authenticate`, `requireRole`, `validate`, `errorMiddleware`, `AppError`, `paginated` e `logger` (Pino), além do registro das novas rotas sob `/api/v1`.
- **`PRD-DEP-04` — Runtime de processo adicional**: capacidade no ambiente de execução/deploy para rodar e monitorar o processo do *worker* (`src/worker.ts` / `npm run worker`) paralelamente ao servidor HTTP (`src/server.ts`).

### Dependências organizacionais e externas
- **`PRD-DEP-05` — Revisão de Segurança (Sofia)**: reserva obrigatória de **2 dias úteis** antes do deploy em produção para auditoria da implementação de HMAC-SHA256, geração/rotação de *secrets* e proteção de logs.
- **`PRD-DEP-06` — Documentação e adoção pelos clientes B2B**: atualização do portal de desenvolvedor pelo PM (Marcos) destacando `at-least-once`, deduplicação via `X-Event-Id` e verificação HMAC, além da preparação dos endpoints receptores HTTPS pelos times de Atlas Comercial, MaxDistribuição e Nova Cargo.

---

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| `PRD-RSK-01` | **Atraso na entrega após fim de novembro / fim do trimestre**, provocando churn da Atlas Comercial | Média | Alto | Escopo enxuto dividido em 3 sprints com itens secundários (e-mail, dashboard, rate limiting, expurgo) explicitamente postergados; reuso máximo da arquitetura já pronta no OMS. |
| `PRD-RSK-02` | **Vazamento de secret de webhook** em logs do cliente ou na própria API (Pino) | Média | Alto | Secret única por endpoint (limita raio de impacto), suporte a rotação com *grace period* de 24h, inclusão de campos de *secret*/assinatura na política de *redact* do Pino (`src/shared/logger/index.ts`) e revisão obrigatória de 2 dias pela Sofia. |
| `PRD-RSK-03` | **Degradação de performance da `webhook_outbox`** por acúmulo de registros entregues no MySQL | Média | Médio | Índices compostos/dedicados em `status` e `created_at`, leitura em *batches* pequenos apenas de pendentes, filtragem de status já na inserção e isolamento de falhas permanentes na tabela `webhook_dead_letter`. Planejar arquivamento pós-30 dias na fase seguinte. |
| `PRD-RSK-04` | **Sobrecarga em receptores de clientes** durante rajadas de pedidos (sem *rate limiting* de saída) | Baixa–Média | Médio | Timeout curto de 10s, payload enxuto sem `items` (teto de 64KB) e monitoramento em produção para habilitar *rate limiting* por cliente se necessário. |
| `PRD-RSK-05` | **Processamento duplicado ou fora de ordem no cliente** devido a retentativas ou futura escala horizontal | Média | Médio | Envio obrigatório de `X-Event-Id` e `X-Timestamp`, documentação destacada de idempotência no portal de desenvolvedor e registro explícito da limitação de *single-worker* nesta fase (com caminho futuro via particionamento por `order_id` ou *lock* pessimista). |
| `PRD-RSK-06` | **Regressão na transação crítica de `OrderService.changeStatus`** afetando pedidos ou estoque | Baixa | Alto | Isolar a publicação em função pura recebendo `tx`, validar payload/tamanho antes/dentro da garantia transacional e cobrir com testes de integração em Vitest + Supertest validando commit e rollback conjunto. |

---

## 11. Critérios de aceitação

A feature será considerada pronta para produção quando todos os critérios abaixo forem satisfeitos:

- **`PRD-CA-01` (Gestão e segurança de cadastro)**: Endpoints de CRUD de webhooks permitem cadastrar, listar por `customerId`, editar e remover configurações; URLs não HTTPS são rejeitadas com erro de validação e a criação retorna uma *secret* única gerada pela plataforma.
- **`PRD-CA-02` (Atomicidade e filtro na inserção)**: Ao alterar o status de um pedido em `OrderService.changeStatus`, eventos são gravados na `webhook_outbox` dentro da mesma transação SQL apenas se houver webhook ativo do cliente inscrito no `toStatus`; falhas na outbox causam rollback integral da mudança de status e estoque.
- **`PRD-CA-03` (Entrega assíncrona e latência)**: O *worker* separado (`src/worker.ts` / `npm run worker`) realiza *polling* a cada 2 segundos e dispara entregas outbound em **< 10 segundos** em condições normais, enviando o snapshot JSON enxuto (sem `items`) e os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`.
- **`PRD-CA-04` (Autenticidade e rotação de secret)**: A assinatura HMAC-SHA256 em `X-Signature` é verificável sobre o corpo da requisição pela *secret* do endpoint; ao rotacionar via API, a *secret* anterior permanece válida em paralelo por **24 horas** e expira após esse prazo.
- **`PRD-CA-05` (Limite de payload)**: Eventos cujo payload ultrapasse **64KB** são recusados com erro sem truncamento.
- **`PRD-CA-06` (Retry e DLQ)**: Falhas HTTP/rede ou timeouts de **10 segundos** disparam até **5 retentativas** (`1m`, `5m`, `30m`, `2h`, `12h`); após a 5ª falha, o evento é movido para `webhook_dead_letter` com payload, motivo e timestamp.
- **`PRD-CA-07` (Histórico de entregas)**: `GET /api/v1/webhooks/:id/deliveries` retorna as últimas 100 entregas com indicador de sucesso/falha, payload, resposta e tempo de resposta.
- **`PRD-CA-08` (Replay restrito e auditado)**: `POST /api/v1/admin/webhooks/dead-letter/:id/replay` aceita apenas tokens com role `ADMIN` (`403` para `OPERATOR`), recoloca o evento na outbox como pendente e registra log de auditoria com identificação do administrador.
- **`PRD-CA-09` (Padrões e revisão de segurança)**: Erros do módulo utilizam `AppError` com prefixo `WEBHOOK_*` tratados pelo `errorMiddleware`, logs usam Pino sem vazar *secrets*, e a revisão de segurança de 2 dias úteis da Sofia foi concluída e aprovada antes do deploy.

---

## 12. Estratégia de testes e validação

A validação seguirá a infraestrutura já existente no repositório (**Vitest** + **Supertest** contra MySQL real, configurada em `vitest.config.ts` com execução sequencial `singleFork: true` e limpeza de base em `tests/setup.ts`), dividida em quatro frentes:

1. **Testes unitários**:
   - Geração e validação da assinatura **HMAC-SHA256** e comportamento da janela dupla de **24 horas** na rotação de *secrets*;
   - Cálculo dos intervalos de *backoff* exponencial (`1m`, `5m`, `30m`, `2h`, `12h`) e transição para DLQ após 5 tentativas;
   - Schemas **Zod** (rejeição de URLs não HTTPS, validação de `OrderStatus`, validação do limite de 64KB) e construção do *snapshot* do payload enxuto.
2. **Testes de integração da API (Vitest + Supertest + MySQL)**:
   - Ciclo completo do CRUD de webhooks e validação do filtro por `customerId` e `OrderStatus`;
   - Integração com `PATCH /api/v1/orders/:id/status`: comprovar gravação na `webhook_outbox` na mesma transação (apenas para status assinados) e *rollback* completo quando ocorrer erro transacional (ex.: `INSUFFICIENT_STOCK` ou falha simulada na outbox);
   - Consulta de histórico em `GET /api/v1/webhooks/:id/deliveries` (limite de 100 registros e metadados de entrega);
   - Controle de acesso em `POST /api/v1/admin/webhooks/dead-letter/:id/replay` garantindo `200/202` para `ADMIN` (com log de auditoria) e `403 FORBIDDEN` para `OPERATOR`, além da verificação dos códigos `WEBHOOK_*` no formato padrão de erro.
3. **Testes ponta a ponta do worker**:
   - Subida do processador com endpoint receptor HTTP controlado em teste simulando: (a) entrega `200 OK` dentro de 10s com conferência de todos os headers e assinatura HMAC; (b) timeout > 10s e erro `5xx` disparando retentativas até mover para `webhook_dead_letter`; (c) replay manual via endpoint `ADMIN` concluindo a entrega após recuperação do receptor.
4. **Revisão de segurança e validação com clientes B2B**:
   - Execução da revisão dedicada de **2 dias úteis** pela Engenheira de Segurança (Sofia), focada em geração de *secrets*, rotação 24h, HMAC-SHA256, validação HTTPS e *redaction* de logs no Pino;
   - Validação assistida em homologação/sandbox com **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** utilizando a documentação do portal de desenvolvedor para confirmar validação de `X-Signature` e deduplicação por `X-Event-Id`.
