# Sistema de Webhooks de Notificação de Pedidos — Pacote de Design Docs

Documentação técnica completa e rastreável da feature **Sistema de Webhooks de Notificação de Pedidos** (*outbound webhooks*) para o Order Management System (`order-management-api`), produzida a partir da transcrição de alinhamento técnico ([TRANSCRICAO.md](./TRANSCRICAO.md)) e da análise direta da base de código existente.

> **Referência ao desafio original**: baseado no repositório [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia). Conforme a restrição do desafio, nenhuma linha de código da aplicação (`src/`, `prisma/`, `tests/`), configuração ou [TRANSCRICAO.md](./TRANSCRICAO.md) foi alterada.

---

## 1. Sobre o desafio

O desafio consiste em transformar a gravação literal de uma reunião técnica de ~55 minutos ([TRANSCRICAO.md](./TRANSCRICAO.md)) — envolvendo Product Manager, Tech Lead, Engenheiros de Pedidos e Plataforma e Engenheira de Segurança — em um pacote completo e acionável de documentos de design para uma nova funcionalidade de **Webhooks Outbound de Notificação de Pedidos** em um OMS já em produção (Node.js, TypeScript, Express, Prisma e MySQL).

O objetivo central é atuar como maestro da IA para produzir **PRD**, **RFC**, **FDD**, **ADRs**, **Tracker de Rastreabilidade** e este **README** mantendo rigorosa separação de altitude entre os documentos (sem redundância entre proposta arquitetural e especificação de implementação), filtrando explicitamente itens descartados ou adiados na call e garantindo rastreabilidade integral contra alucinações por meio de referências verificáveis à transcrição e ao código-fonte.

---

## 2. Ferramentas de IA utilizadas

- **Antigravity — Agente em Modo Planejamento (Gemini)**: responsável pela análise profunda do repositório (`src/`, `prisma/`, `tests/`), leitura estruturada de [TRANSCRICAO.md](./TRANSCRICAO.md), definição da arquitetura documental (alturas de PRD, RFC, FDD e ADRs), filtragem de escopo vs. itens descartados/adiados, identificação de lacunas técnicas entre a transcrição e o código real e revisão crítica de cada plano antes da escrita.
- **Antigravity — Agente em Modo Execução e Verificação**: responsável pela geração disciplinada dos documentos Markdown a partir dos planos validados, leitura integral pós-edição de cada artefato gerado e execução de scripts read-only em PowerShell para validação cruzada automatizada de links, caminhos de arquivos reais e timestamps de [TRANSCRICAO.md](./TRANSCRICAO.md) no [docs/TRACKER.md](./docs/TRACKER.md).

---

## 3. Workflow adotado

O processo seguiu uma cadência incremental em **exploração → planejamento explícito → geração → auditoria automatizada**, garantindo consistência cruzada de identificadores (`PRD-*`, `RFC-*`, `FDD-*`, `ADR-*`) desde o início:

1. **Exploração profunda da codebase e da transcrição**: leitura completa de `package.json`, `tsconfig.json`, `docker-compose.yml`, `prisma/schema.prisma`, `src/app.ts`, `src/server.ts`, `src/routes/index.ts`, `src/middlewares/*`, `src/shared/*`, `src/modules/orders/*` (especialmente `OrderService.changeStatus` e a máquina de estados em `order.status.ts`), `tests/*` e `TRANSCRICAO.md`.
2. **Produção do [PRD](./docs/PRD.md)**: consolidação da visão de produto, problema de negócio (Atlas Comercial, MaxDistribuição e Nova Cargo), metas quantitativas (`< 10s`, `3 sprints`, `5 tentativas / ~15h`), 12 requisitos funcionais, 8 requisitos não funcionais e 8 itens explicitamente fora de escopo.
3. **Produção do [RFC](./docs/RFC.md)**: formalização da proposta arquitetural concisa para revisão dos participantes da reunião, com diagrama Mermaid, 5 alternativas descartadas (com trade-offs), 5 questões em aberto, impactos/riscos e definição dos nomes canônicos dos 6 ADRs.
4. **Produção do [FDD](./docs/FDD.md)**: especificação técnica acionável cobrindo modelagem das 4 novas tabelas Prisma/MySQL, 5 fluxos detalhados, 7 endpoints públicos sob `/api/v1` + contrato de disparo outbound, matriz de 11 códigos `WEBHOOK_*`, estratégias de resiliência, observabilidade (métricas, logs Pino e tracing por `X-Request-Id`) e a seção obrigatória **"Integração com o sistema existente"** referenciando 10 conjuntos de arquivos reais.
5. **Produção dos [ADRs](./docs/adrs/README.md)**: elaboração dos 6 registros individuais no padrão MADR (`ADR-001` a `ADR-006`) cobrindo todas as 6 decisões principais da reunião, além da atualização do índice em `docs/adrs/README.md`.
6. **Produção e auditoria do [Tracker](./docs/TRACKER.md)**: mapeamento de 146 itens identificáveis (100% dos IDs do pacote) com validação automatizada via script garantindo zero timestamps inexistentes e zero caminhos inválidos.
7. **Documentação do processo e validação final**: substituição deste `README.md` e verificação final de links e `git status`.

---

## 4. Prompts customizados

Abaixo estão três prompts representativos utilizados e adaptados ao longo da jornada para direcionar a IA com restrições objetivas:

### Prompt 1 — Análise profunda do repositório e cruzamento com a transcrição
```text
Analise profundamente o repositório existente (src/, prisma/, tests/, package.json, docker-compose.yml) e o arquivo TRANSCRICAO.md sem alterar nenhum arquivo de código.

Mapeie:
1. Como o sistema atual funciona (módulos, DI em src/app.ts, prefixo /api/v1, middlewares de auth/validação/erro, logger Pino e schema Prisma).
2. O funcionamento exato da máquina de estados em src/modules/orders/order.status.ts e da transação em OrderService.changeStatus (src/modules/orders/order.service.ts).
3. Tudo o que foi decidido na reunião vs. o que foi explicitamente descartado, adiado ou deixado em aberto.
4. Divergências ou nuances entre o que foi falado na call e o código real (ex.: prefixo de rotas, casing, JWT sem customerId, políticas de redact no logger).
```

### Prompt 2 — Especificação técnica acionável do FDD com integração real
```text
Produza docs/FDD.md no nível acionável para um desenvolvedor iniciar a implementação da feature de Webhooks Outbound, respeitando rigorosamente TRANSCRICAO.md, docs/PRD.md, docs/RFC.md e o código-fonte.

Requisitos obrigatórios:
- Use o prefixo /api/v1 de src/app.ts em todos os endpoints; mantenha DTOs internos em camelCase e o payload outbound em snake_case conforme [09:43] Diego.
- Inclua modelagem Prisma/MySQL com PKs UUID Char(36), fluxos detalhados (criação na outbox, worker em polling de 2s, retry/backoff 1m/5m/30m/2h/12h, DLQ e replay ADMIN, rotação de secret com grace period de 24h).
- Documente todos os contratos públicos com payloads completos, headers (X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id) e status codes.
- Crie a matriz de erros no padrão WEBHOOK_*, estratégias de resiliência e observabilidade (métricas, logs Pino e correlação por X-Request-Id).
- Na seção "Integração com o sistema existente", cite caminhos reais verificados no repositório e descreva exatamente como cada arquivo será estendido ou reutilizado.
- Não invente requisitos ausentes da transcrição ou do código.
```

### Prompt 3 — Geração e auditoria anti-alucinação do Tracker de Rastreabilidade
```text
Produza docs/TRACKER.md no formato exato:
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |

Regras estritas:
1. Cubra 100% dos IDs identificáveis definidos em docs/PRD.md, docs/RFC.md, docs/FDD.md e docs/adrs/ADR-001..006.
2. Para Fonte = TRANSCRICAO, use exclusivamente timestamps e falantes literais presentes em TRANSCRICAO.md no formato [hh:mm] Nome.
3. Para Fonte = CODIGO, informe um caminho de arquivo real existente no repositório.
4. Após gerar o arquivo, execute uma verificação automatizada que valide: 0 IDs faltantes ou duplicados, >= 70% de linhas TRANSCRICAO, >= 5 linhas CODIGO, 100% dos caminhos válidos em disco e 100% dos timestamps encontrados em TRANSCRICAO.md.
```

---

## 5. Iterações e ajustes

Ao todo, o pacote foi construído ao longo de **5 ciclos principais** (exploração inicial e alinhamento, geração e refinamento de PRD/RFC, detalhamento técnico do FDD, formalização dos 6 ADRs e auditoria cruzada via Tracker). Os principais ajustes necessários durante as revisões críticas foram:

1. **Resolução de conflito de nomenclatura dos ADRs**: o arquivo base `docs/adrs/README.md` trazia como exemplo `0001-titulo-da-decisao.md`, mas os critérios do desafio exigem `ADR-NNN-titulo-em-kebab-case.md`. Os links em [docs/RFC.md](./docs/RFC.md) foram padronizados para `ADR-001` a `ADR-006` antes da criação dos arquivos, e `docs/adrs/README.md` foi convertido em índice oficial alinhado à convenção final.
2. **Harmonização de rotas (`/api/v1`) e convenção de *casing* (`camelCase` vs `snake_case`)**: na transcrição os participantes falam em rotas sem prefixo (`/orders`, `/webhooks/:id/deliveries`, `/admin/webhooks/...`), porém a inspeção de `src/app.ts` mostrou que toda a API é montada sob `/api/v1` e usa `camelCase` nos schemas Zod, enquanto o payload JSON outbound definido em `[09:43]` usa `snake_case`. Ajustamos todos os documentos para explicitar `/api/v1` e delimitar claramente o *casing* interno vs. externo.
3. **Ajustes técnicos revelados pela leitura do código real**:
   - Em `src/shared/logger/index.ts`, identificou-se que `redactPaths` censura `password`, `token` e `authorization`, mas ainda não censura `secret`/`previousSecret`/`x-signature`; essa lacuna foi transformada em requisito explícito de integração e risco mitigado no RFC, no FDD e no `ADR-004`.
   - Na modelagem do banco no FDD, substituiu-se o tipo `TEXT` do MySQL (limite de 65.535 bytes) por `MEDIUMTEXT` para comportar integralmente o teto de **64KB (65.536 bytes)** exigido na reunião sem risco de truncamento silencioso.
   - Identificou-se que `OrderService.create` cria pedidos em `PENDING` fora de `OrderService.changeStatus`; registrou-se explicitamente em `RFC-OPEN-05` e no escopo do FDD que o disparo inicial cobre apenas transições em `changeStatus`.
4. **Validação automatizada de rastreabilidade no `docs/TRACKER.md`**: após estruturar IDs únicos em todos os documentos, executou-se um script PowerShell para auditar as 146 linhas da tabela contra `TRANSCRICAO.md` e os arquivos do disco, confirmando 100% de cobertura dos IDs (83,56% `TRANSCRICAO` e 16,44% `CODIGO`) e zero erros de referência.

---

## 6. Como navegar a entrega

### Mapa dos artefatos entregues

| Ordem Sugerida | Documento | Caminho | Papel na Entrega |
| --- | --- | --- | --- |
| **1º** | **PRD** | [docs/PRD.md](./docs/PRD.md) | Contexto de negócio, problema dos clientes B2B, métricas, escopo incluso/excluído, 12 RFs, 8 RNFs, riscos e estratégia de testes |
| **2º** | **RFC** | [docs/RFC.md](./docs/RFC.md) | Proposta arquitetural concisa para revisão, diagrama macro, 5 alternativas descartadas, 5 questões em aberto e links para os ADRs |
| **3º** | **Índice de ADRs** | [docs/adrs/README.md](./docs/adrs/README.md) | Visão geral e links para todas as decisões arquiteturais formalizadas |
| **3º (a)** | **ADR-001** | [docs/adrs/ADR-001-outbox-no-mysql.md](./docs/adrs/ADR-001-outbox-no-mysql.md) | Padrão *Transactional Outbox* no MySQL com snapshot e filtro na inserção |
| **3º (b)** | **ADR-002** | [docs/adrs/ADR-002-worker-separado-em-polling.md](./docs/adrs/ADR-002-worker-separado-em-polling.md) | *Worker* em processo Node.js separado com *polling* de 2 segundos |
| **3º (c)** | **ADR-003** | [docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md](./docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Timeout 10s, retry 5x (`1m/5m/30m/2h/12h`), DLQ separada e replay `ADMIN` |
| **3º (d)** | **ADR-004** | [docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md](./docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md) | Autenticação HMAC-SHA256, *secret* por endpoint e rotação com *grace period* de 24h |
| **3º (e)** | **ADR-005** | [docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md](./docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantia `at-least-once` e deduplicação pelo receptor via `X-Event-Id` |
| **3º (f)** | **ADR-006** | [docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md](./docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões do OMS (`AppError`, `WEBHOOK_*`, Pino, Zod, módulos e `tx`) |
| **4º** | **FDD** | [docs/FDD.md](./docs/FDD.md) | Especificação acionável de implementação: tabelas, fluxos, contratos HTTP, erros `WEBHOOK_*`, resiliência, observabilidade e integração com o código existente |
| **5º** | **Tracker** | [docs/TRACKER.md](./docs/TRACKER.md) | Matriz de rastreabilidade cruzada ligando 146 itens à [TRANSCRICAO.md](./TRANSCRICAO.md) ou ao código-fonte |

### Ordem de leitura recomendada
1. Comece pelo **[PRD](./docs/PRD.md)** para entender o problema de negócio, prazos, metas e o que ficou explicitamente fora de escopo.
2. Leia o **[RFC](./docs/RFC.md)** para compreender a visão arquitetural proposta, por que alternativas como disparo síncrono, Redis Streams e triggers MySQL foram descartadas e quais pontos ficaram em aberto.
3. Consulte os **[ADRs](./docs/adrs/README.md)** para aprofundar o racional e os trade-offs de cada decisão fechada.
4. Avance para o **[FDD](./docs/FDD.md)** para consultar modelagem, fluxos, contratos de API, matriz de erros `WEBHOOK_*`, observabilidade e pontos exatos de integração no código existente.
5. Utilize o **[Tracker](./docs/TRACKER.md)** sempre que quiser auditar a origem exata (`[hh:mm] Nome` em [TRANSCRICAO.md](./TRANSCRICAO.md) ou arquivo em `src/`/`prisma/`) de qualquer requisito, decisão ou restrição.
