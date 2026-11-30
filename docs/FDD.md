# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Feature** | Sistema de Webhooks de Notificação de Pedidos (Outbound Webhooks) |
| **Sistema / Repositório** | `order-management-api` (Node.js ≥ 20, TypeScript 5.6, Express 4.21, Prisma 5.22, MySQL 8.0) |
| **Módulo Alvo** | `src/modules/webhooks/` |
| **Entrypoint Worker** | `src/worker.ts` (script `npm run worker`) |
| **Documentos Relacionados** | [PRD](./PRD.md) · [RFC](./RFC.md) · [ADRs](./adrs/) |
| **Prazo Estimado** | 3 sprints (incluindo 2 dias úteis de revisão de segurança pela Sofia) |

---

## 1. Contexto e motivação técnica

O `order-management-api` é uma API REST modular em Node.js (ESM), TypeScript (`strict: true`), Express, Prisma ORM e MySQL 8.0, com validação via Zod, autenticação JWT (`ADMIN` / `OPERATOR`), erros centralizados sobre `AppError` e logs estruturados com Pino. Hoje o sistema gerencia usuários, clientes, produtos e pedidos (`src/modules/`), mas não possui qualquer mecanismo de publicação de eventos ou notificações externas.

O ponto nevrálgico de negócio está em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que já executa uma transação SQL (`this.prisma.$transaction`) atualizando `orders`, inserindo auditoria em `order_status_history` e debitando ou repondo `stockQuantity` em `products`. Disparar requisições HTTP externas dentro dessa transação bloquearia o pool de banco diante de receptores lentos e tornaria impossível lidar com falhas de rede sem corromper ou reverter mudanças legítimas de pedidos.

Para atender à meta de latência **< 10 segundos** sem adicionar nova infraestrutura (como Redis Streams), a implementação adota o padrão **Transactional Outbox no MySQL** combinado a um **worker em processo Node.js separado** em *polling* de **2 segundos**.

### Estrutura de arquivos proposta para implementação

```text
src/
├── worker.ts                              # Entrypoint isolado do processo worker (npm run worker)
└── modules/
    └── webhooks/
        ├── webhook.routes.ts              # Rotas /webhooks e /admin/webhooks
        ├── webhook.controller.ts          # Handlers HTTP Express
        ├── webhook.service.ts             # Regras de CRUD, rotação de secret, entregas e replay DLQ
        ├── webhook.repository.ts          # Queries Prisma para CRUD, entregas e DLQ
        ├── webhook.schemas.ts             # Schemas Zod (body, params, query, HTTPS obrigatório)
        ├── webhook.errors.ts              # Subclasses de AppError com prefixo WEBHOOK_*
        ├── webhook.signer.ts              # Geração de secrets e assinatura HMAC-SHA256
        ├── webhook.publisher.ts           # Função pura publishWebhookEvent(tx, ...) + snapshot
        └── webhook.processor.ts           # Polling loop, dispatch HTTP (10s), retry/backoff e DLQ
```

---

## 2. Objetivos técnicos

- **`FDD-OBJ-01` (Atomicidade transacional)**: Gravar eventos na tabela `webhook_outbox` dentro da mesma transação `tx` de `OrderService.changeStatus` por meio da função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)`, aplicando filtro de status na inserção e validando o teto de **64KB (65.536 bytes)** no *snapshot* serializado.
- **`FDD-OBJ-02` (Isolamento de execução e SLA de latência)**: Executar o consumidor da *outbox* em processo Node.js independente (`src/worker.ts`) com `PrismaClient` próprio na mesma `DATABASE_URL`, consultando lotes pequenos a cada **2.000 ms** sobre índices em `status` e `created_at` para atingir latência ponta a ponta **< 10 segundos**.
- **`FDD-OBJ-03` (Entrega resiliente `at-least-once`)**: Garantir deduplicação no receptor via header `X-Event-Id`, timeout HTTP de **10 segundos**, **5 tentativas** com *backoff* exponencial (`1m`, `5m`, `30m`, `2h`, `12h`), isolamento de falhas permanentes em `webhook_dead_letter` e *replay* manual auditado exclusivo para `ADMIN`.
- **`FDD-OBJ-04` (Segurança e integridade)**: Assinar o corpo exato enviado com **HMAC-SHA256** (`X-Signature`), gerar *secret* exclusiva por endpoint, suportar rotação com *grace period* de **24 horas** e exigir URLs `https://` na camada Zod.
- **`FDD-OBJ-05` (Contratos completos sob `/api/v1`)**: Expor CRUD de webhooks, rotação de *secret*, histórico das últimas **100 entregas** (`GET /api/v1/webhooks/:id/deliveries`) e replay administrativo (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`).
- **`FDD-OBJ-06` (Reuso dos padrões do repositório)**: Reaproveitar `AppError` (códigos `WEBHOOK_*`), `errorMiddleware`, `validate`, `authenticate`, `requireRole('ADMIN')`, `paginated()`, `createPrismaClient()` e `logger` (Pino com *redaction* estendida).

---

## 3. Escopo e exclusões

### Escopo técnico
1. **Modelagem Prisma/MySQL aditiva (`prisma/schema.prisma`)**: criação de 4 tabelas (`webhooks`, `webhook_outbox`, `webhook_deliveries`, `webhook_dead_letter`) com chaves primárias UUID `Char(36)`.
2. **Novo módulo `src/modules/webhooks/`**: camada HTTP, serviços, repositórios, assinador HMAC, publicador transacional e processador de entregas.
3. **Extensão pontual de pedidos**: invocação de `publishWebhookEvent` dentro de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`).
4. **Novo processo worker**: `src/worker.ts` + script `"worker"` / `"worker:start"` em `package.json`.

### Exclusões técnicas explícitas
- **Inbound webhooks**: não há endpoints para receber eventos de clientes.
- **Infraestrutura externa de filas / triggers MySQL**: proibido uso de Redis Streams, RabbitMQ, SQS ou triggers SQL.
- **Arquivamento/expurgo da outbox**: limpeza de linhas `DELIVERED` após ~30 dias fica fora desta fase.
- **Escala multi-worker e ordering global**: sem particionamento por `order_id`, sem *lock* pessimista (`SELECT ... FOR UPDATE SKIP LOCKED`) e sem garantia de ordenação global; apenas *single-worker* com ordenação implícita por `order_id`.
- **Semântica `exactly-once` e rate limiting de saída**: entrega é `at-least-once`; controle de rajada por cliente será avaliado após observação em produção.
- **Notificação por e-mail, dashboard visual e `items` no payload**: fora de escopo; `OrderService.create` (criação inicial em `PENDING`) também não dispara webhook salvo extensão explícita após revisão.

---

## 4. Fluxos detalhados

### 4.1 Modelagem de dados (Prisma / MySQL)

Todas as tabelas utilizam `id String @id @default(uuid()) @db.Char(36)` e collation `utf8mb4_unicode_ci`, mantendo fidelidade ao padrão de `prisma/schema.prisma`:

| Tabela (`@@map`) | Colunas Principais | Índices e Observações |
| --- | --- | --- |
| `webhooks` | `id`, `customerId` (FK `customers`), `url` (`VarChar(500)`), `secret` (`VarChar(128)`), `previousSecret` (`VarChar(128)?`), `previousSecretExpiresAt` (`DateTime?`), `events` (`Json` — array de `OrderStatus`), `active` (`Boolean @default(true)`), `createdById` (`Char(36)`), `createdAt`, `updatedAt` | `@@index([customerId, active])`; `secret` nunca retornado em listagens/GET |
| `webhook_outbox` | `id` (`Char(36)`), `webhookId` (`Char(36)`), `orderId` (`Char(36)`), `eventId` (`Char(36)`), `eventType` (`VarChar(64)`), `payload` (`MediumText` — snapshot JSON ≤ 64KB), `status` (`Enum: PENDING, PROCESSING, DELIVERED, FAILED`), `attempts` (`Int @default(0)`), `nextAttemptAt` (`DateTime @default(now())`), `lastError` (`Text?`), `requestId` (`VarChar(64)?`), `createdAt`, `updatedAt`, `deliveredAt` (`DateTime?`) | `@@index([status, nextAttemptAt, createdAt])`, `@@index([status, createdAt])`, `@@index([orderId])`, `@@index([eventId])` |
| `webhook_deliveries` | `id`, `webhookId` (FK `webhooks` onDelete Cascade), `outboxId` (`Char(36)`), `eventId` (`Char(36)`), `attemptNumber` (`Int`), `success` (`Boolean`), `httpStatus` (`Int?`), `payload` (`MediumText`), `responseBody` (`Text?`), `responseTimeMs` (`Int`), `errorMessage` (`Text?`), `deliveredAt` (`DateTime @default(now())`) | `@@index([webhookId, deliveredAt])`, `@@index([eventId])`; consulta retorna no máximo 100 últimas entradas |
| `webhook_dead_letter` | `id`, `originalOutboxId` (`Char(36)`), `webhookId` (FK `webhooks`), `orderId` (`Char(36)`), `eventId` (`Char(36)`), `eventType` (`VarChar(64)`), `payload` (`MediumText`), `failureReason` (`Text`), `attempts` (`Int`), `failedAt` (`DateTime @default(now())`), `replayedAt` (`DateTime?`), `replayedById` (`Char(36)?`) | `@@index([webhookId, failedAt])`, `@@index([replayedAt])` |

> **Nota sobre `MediumText` vs `Text` no MySQL**: `TEXT` no MySQL comporta até 65.535 bytes (1 byte abaixo de 64KB = 65.536 bytes). Usar `@db.MediumText` garante suporte integral ao limite exato de **64KB (65.536 bytes)** em UTF-8 sem risco de truncamento pelo banco.

---

### 4.2 `FDD-FLX-01` — Criação do evento na outbox (`OrderService.changeStatus`)

```mermaid
sequenceDiagram
    participant C as "Cliente HTTP / Operador"
    participant OS as "OrderService.changeStatus"
    participant PUB as "publishWebhookEvent(tx, ...)"
    participant DB as "MySQL (Transacao tx)"

    C->>OS: PATCH /api/v1/orders/:id/status
    OS->>DB: BEGIN TRANSACTION
    OS->>DB: findUnique(order) + valida canTransition + debit/replenishStock
    OS->>DB: update(orders.status) + create(order_status_history)
    OS->>PUB: publishWebhookEvent(tx, updatedOrder, from, to)
    PUB->>DB: findMany(webhooks WHERE customerId AND active = true)
    alt Nenhum webhook assina toStatus
        PUB-->>OS: return (0 linhas inseridas)
    else Um ou mais webhooks assinam toStatus
        PUB->>PUB: Gera UUID eventId + snapshot JSON (snake_case, sem items)
        PUB->>PUB: Valida Buffer.byteLength(json, 'utf8') <= 65536
        alt Payload > 64KB
            PUB--xOS: throw WebhookPayloadTooLargeError (ROLLBACK)
        else Payload <= 64KB
            PUB->>DB: createMany(webhook_outbox, status=PENDING)
        end
    end
    OS->>DB: COMMIT
    OS-->>C: 200 OK (OrderWithRelations)
```

1. `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) mantém todas as validações atuais (`NotFoundError`, `ConflictError`, `InvalidStatusTransitionError`, `debitStock`/`replenishStock`), atualiza `orders` e cria o registro em `order_status_history` usando o mesmo `tx`.
2. Antes de encerrar a transação, invoca `await publishWebhookEvent(tx, refreshedOrder, from, to, requestId)`.
3. `publishWebhookEvent` busca todos os registros em `webhooks` com `customerId = order.customerId` e `active = true` e filtra em memória os que possuem `to` no array `events` (**filtro na inserção**, evitando gravar eventos sem assinante).
4. Para cada webhook elegível:
   - Gera `eventId = uuidv4()` (usando `uuid`, já presente em `package.json`).
   - Monta o snapshot JSON imutável com `event_id`, `event_type: "order.status_changed"`, `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents` (sem `items`).
   - Serializa exatamente uma vez (`const serialized = JSON.stringify(payload)`) e valida `Buffer.byteLength(serialized, 'utf8') <= 65_536`. Caso exceda, lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`, HTTP 422), provocando **rollback completo** de `orders`, `order_status_history` e `products`.
   - Insere na `webhook_outbox` com `id = eventId`, `eventId = eventId`, `status = 'PENDING'`, `attempts = 0`, `nextAttemptAt = new Date()`, `payload = serialized` e `requestId`.

---

### 4.3 `FDD-FLX-02` — Processamento pelo Worker (`src/worker.ts` + `webhook.processor.ts`)

```mermaid
flowchart TD
    START["Inicio ciclo polling (a cada 2000ms)"] --> FETCH["Busca batch (take: 20) status=PENDING e nextAttemptAt <= now ORDER BY createdAt ASC"]
    FETCH --> EMPTY{"Batch vazio?"}
    EMPTY -->|Sim| SLEEP["Aguarda 2000ms"]
    EMPTY -->|Nao| LOCK["Atualiza item para status=PROCESSING"]
    LOCK --> WH{"Webhook existe e active=true?"}
    WH -->|Nao| DLQ_INACTIVE["Move para webhook_dead_letter + status=FAILED"]
    WH -->|Sim| SIGN["Calcula X-Timestamp + X-Signature HMAC-SHA256 sobre payload"]
    SIGN --> HTTP["POST webhook.url (timeout 10s via AbortSignal.timeout)"]
    HTTP --> DEL["Registra tentativa em webhook_deliveries (status, responseTimeMs, body)"]
    DEL --> OK{"HTTP 2xx?"}
    OK -->|Sim| DONE["Atualiza outbox status=DELIVERED, deliveredAt=now"]
    OK -->|Nao / Timeout / Rede| RETRY{"attempts + 1 < 5?"}
    RETRY -->|Sim| BACKOFF["Calcula nextAttemptAt = now + backoff[attempts] e volta para PENDING"]
    RETRY -->|Nao| DLQ["Transacao: cria webhook_dead_letter + outbox status=FAILED"]
```

1. **Inicialização (`src/worker.ts`)**: cria instância dedicada de `PrismaClient` via `createPrismaClient()` (`src/config/database.ts`), recupera eventuais registros órfãos em `status = 'PROCESSING'` de um encerramento abrupto anterior voltando-os para `PENDING`, e inicia o loop sequencial com intervalo de **2.000 ms** após o término de cada ciclo.
2. **Leitura paginada em lote**: consulta `webhook_outbox` filtrando `status = 'PENDING'` e `nextAttemptAt <= now`, `orderBy: { createdAt: 'asc' }`, `take: 20`. Em modo *single-worker*, processar em ordem de `createdAt` preserva a ordenação implícita por `order_id`.
3. **Execução da entrega (`webhook.processor.ts`)**:
   - Atualiza `status = 'PROCESSING'` antes da chamada de rede.
   - Usa o `payload` já serializado como corpo bruto da requisição (garantindo que o HMAC seja calculado exatamente sobre os bytes enviados).
   - Gera `X-Timestamp` (ISO 8601 do momento do envio) e assina o payload com `secret` (e `previousSecret` caso `previousSecretExpiresAt > now`).
   - Dispara `fetch(webhook.url, { method: 'POST', headers, body: outbox.payload, signal: AbortSignal.timeout(10_000) })`.
   - Mede `responseTimeMs` com `process.hrtime.bigint()`.
   - Captura `responseBody` truncado a 4.000 caracteres ao persistir em `webhook_deliveries` para evitar crescimento descontrolado do banco por respostas HTML extensas de terceiros.
   - Se `response.ok` (`200–299`), atualiza `webhook_outbox` para `status = 'DELIVERED'` e `deliveredAt = new Date()`.

---

### 4.4 `FDD-FLX-03` — Retry e Backoff Exponencial

Quando a requisição falha (status fora de `2xx`, erro DNS/TLS/conexão ou `TimeoutError`/`AbortError` após 10s):
1. Grava o registro da tentativa falha em `webhook_deliveries` com `success = false`, `httpStatus` (quando houver resposta HTTP), `responseTimeMs` e `errorMessage`.
2. Incrementa `nextAttempts = outbox.attempts + 1`.
3. Se `nextAttempts < 5`:
   - Consulta a tabela fixa de intervalos: `[60_000, 300_000, 1_800_000, 7_200_000, 43_200_000]` ms (`1m`, `5m`, `30m`, `2h`, `12h`).
   - Atualiza `webhook_outbox` para `status = 'PENDING'`, `attempts = nextAttempts`, `nextAttemptAt = new Date(Date.now() + delayMs)` e `lastError`.

> **Nota sobre a janela de 5 tentativas (`[09:15]–[09:17]`)**: O desenho prevê teto de **5 tentativas** com progressão `1m → 5m → 30m → 2h → 12h`. Se o disparo inicial (`T0`) falhar, os reenvios seguem a progressão até esgotar o teto de 5 tentativas/falhas e encaminhar para a DLQ (~15h de cobertura total). Caso o time deseje que a tentativa inicial ocorra imediatamente + 5 retentativas (6 execuções totais cobrindo `1m + 5m + 30m + 2h + 12h = 14h36m`), basta parametrizar `MAX_ATTEMPTS = 6` vs `5` em `webhook.processor.ts`; o FDD adota a constante explícita `WEBHOOK_MAX_ATTEMPTS` (padrão `5` execuções após inserção, configurável no módulo conforme alinhamento final de sprint).

---

### 4.5 `FDD-FLX-04` — Movimentação para DLQ e Replay Manual (`ADMIN`)

1. **Movimentação automática para DLQ**: ao atingir o teto de falhas sem sucesso, o *worker* executa `prisma.$transaction`:
   - Insere registro em `webhook_dead_letter` com `originalOutboxId`, `webhookId`, `orderId`, `eventId`, `eventType`, `payload`, `failureReason`, `attempts` e `failedAt`.
   - Atualiza `webhook_outbox` para `status = 'FAILED'` e `lastError = failureReason`.
2. **Replay manual via API (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`)**:
   - Protegido por `authenticate` e `requireRole('ADMIN')`.
   - Em `prisma.$transaction(async (tx) => ...)`:
     - Busca o registro em `webhook_dead_letter`; se não existir, lança `WebhookDeadLetterNotFoundError` (`404 WEBHOOK_DEAD_LETTER_NOT_FOUND`).
     - Se `replayedAt !== null`, lança `WebhookDeadLetterAlreadyReplayedError` (`409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`).
     - Verifica o webhook associado; se estiver inativo (`active = false`), lança `WebhookInactiveError` (`409 WEBHOOK_INACTIVE`).
     - Insere nova linha na `webhook_outbox` com novo `id = uuidv4()`, **preservando o `eventId` e o `payload` originais** (mantendo o `X-Event-Id` idempotente para o cliente), `status = 'PENDING'`, `attempts = 0` e `nextAttemptAt = now`.
     - Marca `replayedAt = now` e `replayedById = req.user.id` em `webhook_dead_letter`.
   - Registra log de auditoria no Pino (`webhook_dlq_replayed`) com `actorUserId`, `actorEmail`, `deadLetterId`, `outboxId` e `eventId`.

---

### 4.6 `FDD-FLX-05` — Rotação de Secret com Grace Period de 24h

1. Ao chamar `POST /api/v1/webhooks/:id/rotate-secret`, o serviço gera `newSecret = crypto.randomBytes(32).toString('hex')` (64 chars hex / 256 bits de entropia).
2. Em transação/update atômico: `previousSecret = currentWebhook.secret`, `secret = newSecret`, `previousSecretExpiresAt = new Date(Date.now() + 24 * 60 * 60 * 1000)`.
3. Durante as 24 horas seguintes, o *worker* verifica se `previousSecret && previousSecretExpiresAt > now`:
   - Calcula `sigCurrent = hmacSha256(secret, rawBody)`.
   - Se dentro da janela de 24h, calcula também `sigPrevious = hmacSha256(previousSecret, rawBody)` e envia `X-Signature: sha256=${sigCurrent},sha256=${sigPrevious}` (permitindo que o cliente valide contra qualquer uma das assinaturas presentes no header durante a migração).
   - Após `previousSecretExpiresAt`, envia apenas `X-Signature: sha256=${sigCurrent}` e a *secret* antiga deixa de ter validade.

---

## 5. Contratos públicos

Todos os endpoints da API OMS estão montados sob `/api/v1` (`src/app.ts`) e exigem header `Authorization: Bearer <jwt>`.

### `FDD-CONT-01` — Criar Webhook (`POST /api/v1/webhooks`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Status Codes**: `201 Created` · `400 Bad Request` (`VALIDATION_ERROR` / `WEBHOOK_INVALID_URL` / `WEBHOOK_INVALID_EVENTS`) · `401 Unauthorized` · `404 Not Found` (`WEBHOOK_CUSTOMER_NOT_FOUND`)

**Request Body:**
```json
{
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```
*Validações Zod*: `customerId` UUID; `url` string URL válida obrigatoriamente iniciando com `https://`; `events` array não vazio de `OrderStatus` distintos; `active` boolean opcional (default `true`).

**Response `201 Created`** *(único momento além da rotação em que `secret` é exibida em texto claro)*:
```json
{
  "id": "8a1f2b3c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/webhooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_9f8e7d6c5b4a3210fedcba9876543210fedcba9876543210fedcba98765432",
  "createdAt": "2026-11-30T14:00:00.000Z",
  "updatedAt": "2026-11-30T14:00:00.000Z"
}
```

---

### `FDD-CONT-02` — Listar Webhooks por Cliente (`GET /api/v1/webhooks`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Query Params**: `customerId` (UUID obrigatório), `page` (default `1`), `pageSize` (1..100, default `20`), `active` (boolean opcional)
- **Status Codes**: `200 OK` · `400 Bad Request` · `401 Unauthorized`

**Response `200 OK`** *(usa `paginated()` de `src/shared/http/response.ts`; omite `secret` e `previousSecret`)*:
```json
{
  "data": [
    {
      "id": "8a1f2b3c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
      "customerId": "550e8400-e29b-41d4-a716-446655440000",
      "url": "https://api.atlascomercial.com.br/webhooks/orders",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-11-30T14:00:00.000Z",
      "updatedAt": "2026-11-30T14:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

---

### `FDD-CONT-03` — Atualizar Webhook (`PATCH /api/v1/webhooks/:id`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Params**: `id` (UUID)
- **Status Codes**: `200 OK` · `400 Bad Request` · `401 Unauthorized` · `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Request Body** *(pelo menos um campo)*:
```json
{
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response `200 OK`**:
```json
{
  "id": "8a1f2b3c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlascomercial.com.br/v2/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "previousSecretExpiresAt": null,
  "createdAt": "2026-11-30T14:00:00.000Z",
  "updatedAt": "2026-11-30T14:15:00.000Z"
}
```

---

### `FDD-CONT-04` — Remover Webhook (`DELETE /api/v1/webhooks/:id`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Params**: `id` (UUID)
- **Status Codes**: `204 No Content` · `400 Bad Request` · `401 Unauthorized` · `404 Not Found` (`WEBHOOK_NOT_FOUND`)
- **Semântica**: remove o registro do webhook; eventos pendentes restantes na *outbox* para esse `webhookId` não serão entregues (movidos para `FAILED`/DLQ se o *worker* os encontrar sem webhook válido).

---

### `FDD-CONT-05` — Rotacionar Secret (`POST /api/v1/webhooks/:id/rotate-secret`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Params**: `id` (UUID)
- **Status Codes**: `200 OK` · `401 Unauthorized` · `404 Not Found` (`WEBHOOK_NOT_FOUND`)

**Request Body**: vazio (`{}`).

**Response `200 OK`**:
```json
{
  "id": "8a1f2b3c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
  "secret": "whsec_11223344556677889900aabbccddeeff11223344556677889900aabbccddeeff",
  "previousSecretExpiresAt": "2026-12-01T14:20:00.000Z",
  "rotatedAt": "2026-11-30T14:20:00.000Z"
}
```

---

### `FDD-CONT-06` — Histórico de Entregas (`GET /api/v1/webhooks/:id/deliveries`)

- **Autorização**: `authenticate` (`ADMIN` ou `OPERATOR`)
- **Params**: `id` (UUID do webhook)
- **Query Params**: `page` (default `1`), `pageSize` (1..100, default `20`)
- **Status Codes**: `200 OK` · `400 Bad Request` · `401 Unauthorized` · `404 Not Found` (`WEBHOOK_NOT_FOUND`)
- **Semântica**: retorna no máximo as **100 entregas mais recentes** (`deliveredAt DESC`) daquele webhook, incluindo status (sucesso/falha), payload enviado, resposta recebida e tempo de resposta em ms.

**Response `200 OK`**:
```json
{
  "data": [
    {
      "id": "d1e2f3a4-b5c6-4d7e-8f9a-0b1c2d3e4f5a",
      "webhookId": "8a1f2b3c-4d5e-6f7a-8b9c-0d1e2f3a4b5c",
      "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "attemptNumber": 1,
      "success": true,
      "httpStatus": 200,
      "payload": {
        "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-30T14:25:01.120Z",
        "order_id": "c7b8d9e0-1234-4567-89ab-cdef01234567",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "550e8400-e29b-41d4-a716-446655440000",
        "total_cents": 150000
      },
      "responseBody": "{\"received\":true}",
      "responseTimeMs": 142,
      "errorMessage": null,
      "deliveredAt": "2026-11-30T14:25:03.260Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

---

### `FDD-CONT-07` — Replay Manual de DLQ (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`)

- **Autorização**: `authenticate` + `requireRole('ADMIN')` (`OPERATOR` recebe `403 FORBIDDEN`)
- **Params**: `id` (UUID do registro em `webhook_dead_letter`)
- **Status Codes**: `202 Accepted` · `401 Unauthorized` · `403 Forbidden` · `404 Not Found` (`WEBHOOK_DEAD_LETTER_NOT_FOUND`) · `409 Conflict` (`WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` / `WEBHOOK_INACTIVE`)

**Request Body**: vazio (`{}`).

**Response `202 Accepted`**:
```json
{
  "deadLetterId": "99887766-5544-4332-8110-aabbccddeeff",
  "outboxId": "a1b2c3d4-e5f6-4789-9012-34567890abcd",
  "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "status": "PENDING",
  "replayedAt": "2026-11-30T15:10:00.000Z",
  "replayedById": "00112233-4455-4667-8899-aabbccddeeff"
}
```

---

### `FDD-CONT-08` — Contrato de Entrega Outbound (`POST <webhook.url>`)

**Headers HTTP enviados pelo Worker:**

| Header | Valor / Formato | Finalidade |
| --- | --- | --- |
| `Content-Type` | `application/json` | Tipo do corpo JSON |
| `X-Event-Id` | UUID v4 (ex.: `f47ac10b-58cc-4372-a567-0e02b2c3d479`) | Chave de idempotência/deduplicação no cliente (`at-least-once`) |
| `X-Signature` | `sha256=<hex>` (ou `sha256=<atual>,sha256=<anterior>` no grace period de 24h) | Assinatura HMAC-SHA256 sobre os bytes exatos do body |
| `X-Timestamp` | ISO 8601 UTC (ex.: `2026-11-30T14:25:03.118Z`) | Timestamp do disparo HTTP (permite detecção de replay attack) |
| `X-Webhook-Id` | UUID v4 do endpoint cadastrado | Identifica qual cadastro de webhook recebeu o disparo |

**Payload JSON Outbound (`snake_case`, teto máximo de 64KB, sem `items`):**
```json
{
  "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-30T14:25:01.120Z",
  "order_id": "c7b8d9e0-1234-4567-89ab-cdef01234567",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "total_cents": 150000
}
```

**Cálculo da assinatura (`webhook.signer.ts`)**:
```ts
crypto.createHmac('sha256', secret).update(rawBody, 'utf8').digest('hex')
```
**Semântica de respostas do receptor**:
- `2xx` (`200–299`): entrega confirmada → `outbox.status = 'DELIVERED'`.
- `3xx / 4xx / 5xx`, timeout (`> 10s`) ou erro de rede: tratado como falha → entra em retry exponencial até o teto e, se persistir, move para `webhook_dead_letter`.

---

## 6. Matriz de erros previstos (`WEBHOOK_*`)

Todos os erros seguem o envelope do `errorMiddleware` (`src/middlewares/error.middleware.ts`): `{ "error": { "code": "...", "message": "...", "details"?: ... } }`.

| ID | Código (`errorCode`) | Classe (`webhook.errors.ts`) | HTTP | Cenário / Gatilho |
| --- | --- | --- | --- | --- |
| `FDD-ERR-01` | `WEBHOOK_NOT_FOUND` | `WebhookNotFoundError` | `404` | `id` de webhook não encontrado em `PATCH`, `DELETE`, `rotate-secret` ou `deliveries` |
| `FDD-ERR-02` | `WEBHOOK_CUSTOMER_NOT_FOUND` | `WebhookCustomerNotFoundError` | `404` | `customerId` informado no `POST /api/v1/webhooks` não existe em `customers` |
| `FDD-ERR-03` | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `WebhookDeadLetterNotFoundError` | `404` | `id` não encontrado em `webhook_dead_letter` no endpoint de replay |
| `FDD-ERR-04` | `WEBHOOK_INVALID_URL` | `WebhookInvalidUrlError` | `400` | URL malformada ou utilizando esquema `http://` em vez de `https://` obrigatório |
| `FDD-ERR-05` | `WEBHOOK_INVALID_EVENTS` | `WebhookInvalidEventsError` | `400` | Lista `events` vazia ou contendo valores fora de `OrderStatus` |
| `FDD-ERR-06` | `WEBHOOK_SECRET_REQUIRED` | `WebhookSecretRequiredError` | `400` | Invariante interna/configuração onde secret está ausente ao assinar ou validar webhook |
| `FDD-ERR-07` | `WEBHOOK_PAYLOAD_TOO_LARGE` | `WebhookPayloadTooLargeError` | `422` | Snapshot serializado excede `65.536` bytes (`64KB`), abortando inserção com rollback |
| `FDD-ERR-08` | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | `WebhookDeadLetterAlreadyReplayedError` | `409` | Tentativa de replay em registro DLQ que já possui `replayedAt` preenchido |
| `FDD-ERR-09` | `WEBHOOK_INACTIVE` | `WebhookInactiveError` | `409` | Tentativa de replay na DLQ para um webhook desativado (`active = false`) |
| `FDD-ERR-10` | `WEBHOOK_DELIVERY_TIMEOUT` | `WebhookDeliveryTimeoutError` | `504` *(uso interno worker/deliveries)* | Receptor não respondeu dentro do timeout de `10.000 ms` |
| `FDD-ERR-11` | `WEBHOOK_DELIVERY_FAILED` | `WebhookDeliveryFailedError` | `502` *(uso interno worker/deliveries)* | Erro de conexão/TLS ou resposta HTTP não-`2xx` retornada pelo receptor |

> **Erros transversais reaproveitados do OMS**: `UNAUTHORIZED` (`401`, sem token ou JWT inválido), `FORBIDDEN` (`403`, usuário `OPERATOR` tentando chamar rota `ADMIN`) e `VALIDATION_ERROR` (`400`, erros genéricos de schema Zod via `validate.middleware.ts`).

---

## 7. Estratégias de resiliência

- **`FDD-RES-01` — Timeouts rígidos**: Toda requisição HTTP outbound utiliza `AbortSignal.timeout(10_000)` (`10s`). Isso impede que receptores travados segurem indefinidamente o ciclo de *polling* do *worker*.
- **`FDD-RES-02` — Retries e Backoff Exponencial**:

| Falha | Intervalo até próximo envio | Tempo acumulado aproximado | Ação após esgotamento |
| --- | --- | --- | --- |
| Falha #1 | **1 minuto** (`60.000 ms`) | 1 min | Reagenda como `PENDING` |
| Falha #2 | **5 minutos** (`300.000 ms`) | 6 min | Reagenda como `PENDING` |
| Falha #3 | **30 minutos** (`1.800.000 ms`) | 36 min | Reagenda como `PENDING` |
| Falha #4 | **2 horas** (`7.200.000 ms`) | 2h 36m | Reagenda como `PENDING` |
| Falha #5 | **12 horas** (`43.200.000 ms`) | ~14h 36m (~15h) | Ao falhar após a última tentativa do ciclo, move para `webhook_dead_letter` (`FAILED`) |

- **`FDD-RES-03` — Idempotência e recuperação de crash**:
  - `X-Event-Id` é gerado uma única vez na inserção na *outbox* e mantido idêntico em todos os retries e em eventuais replays da DLQ, permitindo deduplicação determinística pelo cliente.
  - No boot do `src/worker.ts`, qualquer linha que tenha ficado presa em `status = 'PROCESSING'` (por queda abrupta do processo Node.js) é resetada para `PENDING`, garantindo `at-least-once`.
- **`FDD-RES-04` — Isolamento e Fallback (DLQ)**:
  - Falhas em entregas externas nunca afetam a API REST nem a transação de pedidos.
  - Eventos esgotados ficam preservados integralmente na `webhook_dead_letter` (payload, motivo, tentativas e timestamp) para diagnóstico e reprocessamento via `POST /api/v1/admin/webhooks/dead-letter/:id/replay`. Fallback por e-mail permanece fora do escopo desta fase.
- **`FDD-RES-05` — Graceful Shutdown (`src/worker.ts`)**:
  - Listeners em `SIGINT` e `SIGTERM` sinalizam parada do loop de *polling*, aguardam a conclusão do item em andamento (limitado ao timeout de 10s), executam `await prisma.$disconnect()` e finalizam com código `0`.

---

## 8. Observabilidade (métricas, logs e tracing)

### `FDD-OBS-01` — Métricas

| Métrica | Tipo | Labels | Objetivo Operacional |
| --- | --- | --- | --- |
| `webhook_outbox_enqueued_total` | Counter | `event_type`, `to_status` | Medir volume de eventos gerados por transição de status |
| `webhook_outbox_pending_count` | Gauge | — | Detectar acúmulo/atraso de fila na tabela `webhook_outbox` |
| `webhook_delivery_attempts_total` | Counter | `status` (`success` \| `failure`), `http_status` | Acompanhar taxa de sucesso vs erro por código HTTP |
| `webhook_delivery_duration_ms` | Histogram | `success` | Medir tempo de resposta dos receptores externos (limite 10s) |
| `webhook_end_to_end_latency_ms` | Histogram | — | Monitorar latência entre `outbox.createdAt` e disparo efetivo (SLA `< 10.000 ms`) |
| `webhook_dlq_moved_total` | Counter | `reason` | Alertar quando eventos atingem falha permanente e vão para DLQ |
| `webhook_dlq_replayed_total` | Counter | — | Auditar frequência de reprocessamentos manuais via admin |

### `FDD-OBS-02` — Logs estruturados (Pino)

Todos os logs utilizam `logger` (`src/shared/logger/index.ts`), mantendo formato JSON estruturado e `isoTime`:
- **Redaction obrigatória**: adicionar `'*.secret'`, `'*.previousSecret'`, `'req.headers["x-signature"]'` e `'headers["X-Signature"]'` em `redactPaths` de `src/shared/logger/index.ts` para impedir vazamento de segredos em logs.
- **Eventos de log padronizados**:
  - `webhook_created` (`webhookId`, `customerId`, `events`, `actorUserId`) — nunca logar `secret`.
  - `webhook_secret_rotated` (`webhookId`, `actorUserId`, `previousSecretExpiresAt`).
  - `webhook_outbox_enqueued` (`outboxId`, `eventId`, `webhookId`, `orderId`, `toStatus`, `requestId`).
  - `webhook_delivery_succeeded` (`outboxId`, `eventId`, `webhookId`, `attempt`, `httpStatus`, `responseTimeMs`, `endToEndMs`, `requestId`).
  - `webhook_delivery_failed` (`outboxId`, `eventId`, `webhookId`, `attempt`, `httpStatus`, `responseTimeMs`, `nextAttemptAt`, `error`, `requestId`).
  - `webhook_moved_to_dlq` (`deadLetterId`, `outboxId`, `eventId`, `webhookId`, `attempts`, `failureReason`, `requestId`).
  - `webhook_dlq_replayed` (**log de auditoria**: `deadLetterId`, `newOutboxId`, `eventId`, `actorUserId`, `actorEmail`, `requestId`).
  - `worker_started` / `worker_shutdown_initiated`.

### `FDD-OBS-03` — Tracing e Correlação

1. A requisição HTTP original `PATCH /api/v1/orders/:id/status` recebe `req.id` (`X-Request-Id`) via `requestLogger` (`src/middlewares/request-logger.middleware.ts`).
2. Esse `requestId` é persistido na coluna `webhook_outbox.requestId` junto ao `eventId` (`X-Event-Id`) e `orderId`.
3. O *worker* propaga `{ requestId, eventId, outboxId, webhookId, orderId }` em todos os logs de tentativa, erro e DLQ, permitindo reconstruir a trilha completa da chamada HTTP até a entrega externa (e servindo de base direta para spans OpenTelemetry futuros).

---

## 9. Dependências e compatibilidade

- **Dependências de runtime existentes (`package.json`)**:
  - **Zero dependências externas novas obrigatórias**: Node.js `>= 20` já fornece `fetch` nativo + `AbortSignal.timeout` e `node:crypto` (`createHmac`, `randomBytes`); `@prisma/client` (`5.22.0`), `express` (`4.21.1`), `zod` (`3.23.8`), `pino` (`9.5.0`) e `uuid` (`11.0.3`) já estão instalados.
- **Compatibilidade com build e banco**:
  - `tsconfig.build.json` compila `"src/**/*.ts"` para `dist/`, portanto `src/worker.ts` e `src/modules/webhooks/*.ts` serão compilados automaticamente para `dist/worker.js`.
  - Migrações Prisma são puramente aditivas (4 tabelas novas), sem quebrar contratos de `/api/v1/auth`, `/api/v1/users`, `/api/v1/customers`, `/api/v1/products` ou `/api/v1/orders`.
  - Novas variáveis opcionais de ambiente (`WEBHOOK_POLL_INTERVAL_MS` default `2000`, `WEBHOOK_HTTP_TIMEOUT_MS` default `10000`, `WEBHOOK_BATCH_SIZE` default `20`) podem ser adicionadas em `src/config/env.ts` com defaults seguros para não quebrar `.env` existentes.
- **Dependências de projeto**:
  - Reserva de **2 dias úteis** para revisão de segurança pela Sofia antes do deploy em produção.
  - Atualização do portal de desenvolvedor pelo Marcos documentando HMAC-SHA256, rotação de 24h e deduplicação via `X-Event-Id`.

---

## 10. Integração com o sistema existente

Esta seção mapeia explicitamente como o módulo de webhooks se conecta aos arquivos reais da base de código atual:

| ID | Arquivo Real do Repositório | Papel Atual | Como o Módulo de Webhooks se Integra |
| --- | --- | --- | --- |
| `FDD-INT-01` | `src/modules/orders/order.service.ts` | Executa `changeStatus` dentro de `this.prisma.$transaction(async (tx) => ...)` atualizando `orders`, `orderStatusHistory` e estoque | Estender `changeStatus` para, logo após `tx.orderStatusHistory.create`, invocar `await publishWebhookEvent(tx, refreshed, from, to, requestId)`. Qualquer erro na outbox (ex.: payload > 64KB) dispara rollback automático de toda a transação. |
| `FDD-INT-02` | `src/modules/orders/order.status.ts` | Define a máquina de estados e transições válidas sobre `OrderStatus` | Reutilizar `OrderStatus` nos schemas Zod de cadastro/edição de webhooks (`z.nativeEnum(OrderStatus)`) e na tipagem do filtro de eventos em `publishWebhookEvent`. |
| `FDD-INT-03` | `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Base `AppError(message, statusCode, errorCode, details)` e subclasses (`NotFoundError`, `ConflictError`, etc.) | Criar `src/modules/webhooks/webhook.errors.ts` estendendo `AppError` (ou `BadRequestError` / `ConflictError` / `UnprocessableEntityError`) para emitir códigos `WEBHOOK_*` mantendo formato uniforme. |
| `FDD-INT-04` | `src/middlewares/error.middleware.ts` | Intercepta `AppError`, `ZodError` e `PrismaClientKnownRequestError` (`P2002`/`P2025`) | Reuso direto sem modificação: todos os erros `WEBHOOK_*` e falhas Zod dos novos endpoints serão serializados automaticamente como `{ error: { code, message, details? } }`. |
| `FDD-INT-05` | `src/middlewares/auth.middleware.ts` | Valida JWT Bearer (`authenticate`, populando `req.user`) e RBAC (`requireRole('ADMIN')`) | Aplicar `authenticate` em todo `buildWebhookRouter`; aplicar `authenticate` + `requireRole('ADMIN')` na rota `/admin/webhooks/dead-letter/:id/replay`, usando `req.user.id` para auditoria do replay. |
| `FDD-INT-06` | `src/middlewares/validate.middleware.ts` | Valida `body`, `query` e `params` com Zod antes dos controllers | Usar `validate({ body, query, params })` em todas as rotas de webhooks para validar UUIDs, URLs `https://`, lista de `OrderStatus` e paginação. |
| `FDD-INT-07` | `src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts` | Configura logger Pino com `redactPaths` e atribui `req.id` (`X-Request-Id`) | Reutilizar `logger` no service e no `src/worker.ts`; adicionar paths de `secret`/`previousSecret`/`x-signature` em `redactPaths`; passar `req.id` ao `OrderService.changeStatus` para correlação na outbox. |
| `FDD-INT-08` | `src/app.ts` e `src/routes/index.ts` | `buildControllers(prisma)` instancia módulos e `buildApiRouter` monta rotas em `/api/v1` | Instanciar `WebhookRepository`, `WebhookService`, `WebhookController` em `buildControllers`, adicionar `webhooks` em `Controllers` e registrar `/webhooks` e `/admin/webhooks` em `buildApiRouter`. |
| `FDD-INT-09` | `src/config/database.ts`, `src/config/env.ts` e `src/server.ts` | Exporta `createPrismaClient()`, valida env com Zod e implementa graceful shutdown HTTP | `src/worker.ts` chama `createPrismaClient()` para abrir seu pool próprio no mesmo MySQL, usa `env` validado e replica o padrão `SIGINT`/`SIGTERM` de `src/server.ts`. |
| `FDD-INT-10` | `prisma/schema.prisma`, `src/shared/http/response.ts` e `tests/setup.ts` | Define models UUID `Char(36)`, helper `paginated()` e limpeza do banco em testes | Adicionar os 4 models de webhooks em `prisma/schema.prisma`, usar `paginated()` em `GET /webhooks` e `GET /webhooks/:id/deliveries`, e limpar as novas tabelas em `beforeEach` de `tests/setup.ts` (antes de `customer`). |

---

## 11. Critérios de aceite técnicos

- **`FDD-CA-01`**: Migração Prisma aplicada sem alterar tabelas legadas; todas as novas tabelas usam PK UUID `Char(36)` e índices em `(status, nextAttemptAt, createdAt)` e `(status, createdAt)`.
- **`FDD-CA-02`**: `OrderService.changeStatus` persiste eventos na `webhook_outbox` somente para webhooks ativos inscritos no `toStatus`, na mesma transação `tx`, fazendo rollback integral se `publishWebhookEvent` lançar `WEBHOOK_PAYLOAD_TOO_LARGE`.
- **`FDD-CA-03`**: `src/worker.ts` roda como processo separado (`npm run worker`), com *polling* de 2s, timeout de 10s (`AbortSignal.timeout`), assinatura HMAC-SHA256 correta e latência ponta a ponta `< 10s` em condições normais.
- **`FDD-CA-04`**: Payload outbound contém exatamente os campos em `snake_case` sem `items`, acompanhado dos headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`.
- **`FDD-CA-05`**: Rotação de *secret* mantém *secret* anterior válida em paralelo por exatas 24 horas e rejeita uso fora do prazo; `GET /api/v1/webhooks` nunca expõe *secrets*.
- **`FDD-CA-06`**: Política de retry executa a progressão `1m / 5m / 30m / 2h / 12h`, grava todas as tentativas em `webhook_deliveries` e move falhas permanentes para `webhook_dead_letter`.
- **`FDD-CA-07`**: `GET /api/v1/webhooks/:id/deliveries` respeita o limite máximo das últimas 100 entregas e `POST /api/v1/admin/webhooks/dead-letter/:id/replay` exige `ADMIN` (`403` para `OPERATOR`) e gera log de auditoria.
- **`FDD-CA-08`**: Suite de testes Vitest + Supertest cobre fluxos unitários, integração transacional e ponta a ponta do worker, e a revisão de segurança de 2 dias úteis da Sofia é aprovada antes do deploy.

---

## 12. Riscos e mitigação

| ID | Risco Técnico | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| `FDD-RSK-01` | **Divergência entre bytes assinados no HMAC e bytes enviados no HTTP** (ex.: re-serialização de JSON no worker) | Média | Alto | Persistir o snapshot já serializado em `webhook_outbox.payload` (`MediumText`) e assinar/enviar exatamente essa mesma string UTF-8 sem parsear e re-serializar. |
| `FDD-RSK-02` | **Eventos presos em `PROCESSING` após crash/restart do worker** | Média | Médio | No bootstrap de `src/worker.ts`, reverter linhas `PROCESSING` para `PENDING` antes de iniciar o loop de *polling* e implementar *graceful shutdown* aguardando o disparo em curso. |
| `FDD-RSK-03` | **Subir múltiplas réplicas do worker acidentalmente** causando envio duplicado concorrente ou quebra de ordenação | Média | Médio | Documentar restrição *single-worker* nos runbooks/deploy; como camada extra futura (`RFC-OPEN-03`), evoluir com lock pessimista ou particionamento por `orderId`. |
| `FDD-RSK-04` | **Respostas HTTP gigantes de clientes inflamando `webhook_deliveries.responseBody`** | Média | Baixo–Médio | Truncar `responseBody` ao persistir em `webhook_deliveries` (ex.: máximo 4.000 chars) e respeitar timeout de leitura de 10s. |
| `FDD-RSK-05` | **Exposição de `secret` em logs do Pino ou respostas de erro** | Baixa–Média | Alto | Omitir `secret` nas projeções de listagem/GET, ampliar `redactPaths` em `src/shared/logger/index.ts` e validar durante a revisão de 2 dias da Sofia. |
