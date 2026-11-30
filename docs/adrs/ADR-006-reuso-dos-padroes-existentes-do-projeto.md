# ADR-006: Reuso Máximo dos Padrões Arquiteturais Existentes do OMS

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-006` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:27]–[09:30]`, `[09:36]`, `[09:40]–[09:41]`, `[09:50]–[09:51]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica para estruturação de código, erros, autenticação, logs e integração entre módulos.

---

## Contexto

O repositório `order-management-api` segue uma arquitetura modular consistente em `src/modules/` (`auth`, `users`, `customers`, `products`, `orders`), na qual cada domínio implementa `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.repository.ts` e `*.schemas.ts`. Toda a aplicação compartilha:
- Composição e montagem de rotas sob `/api/v1` em `src/app.ts` (`buildControllers`) e `src/routes/index.ts` (`buildApiRouter`);
- Autenticação JWT e RBAC em `src/middlewares/auth.middleware.ts` (`authenticate`, `requireRole`);
- Validação Zod em `src/middlewares/validate.middleware.ts` (`validate`);
- Tratamento centralizado de erros em `src/middlewares/error.middleware.ts` sobre `AppError` (`src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`, com códigos específicos como `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK`);
- Logger Pino em `src/shared/logger/index.ts` e correlação de `X-Request-Id` em `src/middlewares/request-logger.middleware.ts`;
- Paginação em `src/shared/http/response.ts` (`paginated`) e PKs UUID `Char(36)` em `prisma/schema.prisma`.

Com o prazo apertado de **3 sprints** (incluindo revisão de segurança) e um time enxuto, introduzir novas frameworks, bibliotecas de log ou padrões paralelos de código aumentaria o custo cognitivo e atrasaria a entrega.

---

## Decisão

Implementar a feature reutilizando integralmente os padrões e componentes existentes da codebase:

1. **Novo módulo em `src/modules/webhooks/`**: seguir a estrutura modular padrão (`webhook.routes.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.schemas.ts`), complementada pelos componentes específicos do domínio (`webhook.errors.ts`, `webhook.signer.ts`, `webhook.publisher.ts`, `webhook.processor.ts`) e pelo entrypoint `src/worker.ts`.
2. **Códigos de erro `WEBHOOK_*` sobre `AppError`**: estender `AppError` (`src/shared/errors/app-error.ts`) mantendo o padrão de códigos de domínio (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`, `WEBHOOK_PAYLOAD_TOO_LARGE`), aproveitando o `errorMiddleware` (`src/middlewares/error.middleware.ts`) sem necessidade de alterá-lo.
3. **Reuso de middlewares, logger e helpers**: utilizar `authenticate`, `requireRole('ADMIN')` (para replay de DLQ), `validate` (Zod, incluindo validação de URL HTTPS), `paginated()`, UUID em todas as PKs e `logger` (Pino, ampliando `redactPaths` para *secrets*).
4. **Acoplamento mínimo em `OrderService.changeStatus`**: integrar `src/modules/orders/order.service.ts` por meio da função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebendo o `Prisma.TransactionClient` (`tx`), evitando injetar todo o `WebhookRepository` no construtor de `OrderService`.

---

## Alternativas Consideradas

### 1. Injetar `WebhookRepository` (ou `WebhookService`) diretamente em `OrderService`
- **Prós**: Mantém estilo 100% orientado a classes injetadas no `buildControllers` de `src/app.ts`.
- **Contras**: Cria dependência estrutural direta de `OrderService` sobre todo o repositório/serviço de webhooks apenas para enfileirar eventos dentro de `changeStatus`.
- **Motivo do descarte**: A função pura recebendo `tx` reduz o acoplamento entre os módulos de pedidos e webhooks (`[09:41] Bruno e Diego`).

### 2. Criar microserviço separado ou adotar novas bibliotecas (logger/HTTP/erros)
- **Prós**: Isolamento físico total de deploy e repositório desde o início.
- **Contras**: Multiplicaria o esforço de setup, CI/CD, autenticação, migrações de banco compartilhado e manutenção em apenas 3 sprints.
- **Motivo do descarte**: Inviável para o prazo e tamanho da equipe; reuso do monolito modular é suficiente (`[09:27]–[09:30] Bruno e Larissa`).

---

## Consequências

### Positivas
- **Velocidade de implementação**: aproveita infraestrutura já testada de autenticação, validação, erros, logs e paginação sem adicionar novas dependências no `package.json`.
- **Consistência de código e contratos**: desenvolvedores que já atuam em `orders`, `customers` ou `products` encontram exatamente os mesmos padrões em `webhooks`.
- **Zero alterações em middlewares centrais de erro/validação**: `errorMiddleware` e `validate` já tratam os novos erros e schemas nativamente.

### Negativas
- O módulo `webhooks` compartilha o mesmo schema Prisma/MySQL e ciclo de deploy do monolito modular (`order-management-api`).
- Exige atenção explícita para não vazar novas propriedades sensíveis (`secret`, `previousSecret`, `x-signature`) no `logger` existente (`src/shared/logger/index.ts`), demandando ajuste em `redactPaths`.

### Trade-off explícito
Escolhemos **manter o módulo dentro do monolito modular `order-management-api` reutilizando toda a base existente** (e conectando `orders` via função pura transacional) em troca de **não ter isolamento físico de um microserviço separado**, priorizando velocidade de entrega, consistência e simplicidade operacional.

---

## Referências
- `src/app.ts` e `src/routes/index.ts`
- `src/modules/orders/order.service.ts` (`changeStatus`, `TxClient`)
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`
- `src/shared/logger/index.ts` e `src/shared/http/response.ts`
- `docs/FDD.md` (`Seção 10 — Integração com o sistema existente`)
