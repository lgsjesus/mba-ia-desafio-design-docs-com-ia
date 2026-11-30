# Architectural Decision Records (ADRs)

Este diretório armazena os ADRs (*Architectural Decision Records*) do **Sistema de Webhooks de Notificação de Pedidos** do OMS (`order-management-api`), no formato MADR e nomeados como `ADR-NNN-titulo-em-kebab-case.md`.

| ID | Título | Status | Arquivo |
| --- | --- | --- | --- |
| `ADR-001` | Padrão Transactional Outbox no MySQL | Aceito | [ADR-001-outbox-no-mysql.md](./ADR-001-outbox-no-mysql.md) |
| `ADR-002` | Worker em Processo Separado com Polling de 2 Segundos | Aceito | [ADR-002-worker-separado-em-polling.md](./ADR-002-worker-separado-em-polling.md) |
| `ADR-003` | Política de Retry com Backoff Exponencial e Dead Letter Queue (DLQ) Separada | Aceito | [ADR-003-retry-backoff-exponencial-e-dlq.md](./ADR-003-retry-backoff-exponencial-e-dlq.md) |
| `ADR-004` | Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h | Aceito | [ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md](./ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md) |
| `ADR-005` | Garantia de Entrega at-least-once com Deduplicação via X-Event-Id | Aceito | [ADR-005-entrega-at-least-once-com-x-event-id.md](./ADR-005-entrega-at-least-once-com-x-event-id.md) |
| `ADR-006` | Reuso Máximo dos Padrões Arquiteturais Existentes do OMS | Aceito | [ADR-006-reuso-dos-padroes-existentes-do-projeto.md](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
