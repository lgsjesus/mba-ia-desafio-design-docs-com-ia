# Tracker de Rastreabilidade — Sistema de Webhooks de Notificação de Pedidos

Este documento mapeia todos os itens identificáveis do pacote de design docs (`docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/ADR-001` a `ADR-006`) à sua origem verificável em `TRANSCRICAO.md` ou no código-fonte existente do repositório `order-management-api`.

- **Total de itens mapeados**: 146 (100% dos IDs definidos nos documentos)
- **Origem `TRANSCRICAO`**: 122 itens (83,6%)
- **Origem `CODIGO`**: 24 itens (16,4%)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| `PRD-OBJ-01` | `docs/PRD.md` | Objetivo | Entregar notificações em tempo real com latência inferior a 10 segundos | `TRANSCRICAO` | `[09:02] Marcos` |
| `PRD-OBJ-02` | `docs/PRD.md` | Objetivo | Concluir entrega em até 3 sprints (incluindo revisão de segurança) para evitar churn | `TRANSCRICAO` | `[09:46] Larissa` |
| `PRD-OBJ-03` | `docs/PRD.md` | Objetivo | Eliminar polling contínuo dos clientes B2B no endpoint GET /orders | `TRANSCRICAO` | `[09:00] Marcos` |
| `PRD-OBJ-04` | `docs/PRD.md` | Objetivo | Cobrir janelas de indisponibilidade de ~15h com 5 tentativas e retenção em DLQ | `TRANSCRICAO` | `[09:17] Diego` |
| `PRD-OBJ-05` | `docs/PRD.md` | Objetivo | Garantir zero chamadas HTTP síncronas e atomicidade na mudança de status | `TRANSCRICAO` | `[09:40] Bruno` |
| `PRD-OOS-01` | `docs/PRD.md` | Fora de Escopo | Descartar inbound webhooks; escopo restrito a notificações outbound | `TRANSCRICAO` | `[09:02] Marcos` |
| `PRD-OOS-02` | `docs/PRD.md` | Fora de Escopo | Adiar alerta ou fallback por e-mail em falhas consecutivas para próxima fase | `TRANSCRICAO` | `[09:37] Larissa` |
| `PRD-OOS-03` | `docs/PRD.md` | Fora de Escopo | Excluir dashboard visual para clientes (projeto separado de frontend) | `TRANSCRICAO` | `[09:40] Larissa` |
| `PRD-OOS-04` | `docs/PRD.md` | Fora de Escopo | Adiar rate limiting de saída por cliente para observação em produção | `TRANSCRICAO` | `[09:39] Diego` |
| `PRD-OOS-05` | `docs/PRD.md` | Fora de Escopo | Excluir arquivamento ou expurgo automático da outbox após 30 dias nesta fase | `TRANSCRICAO` | `[09:08] Diego` |
| `PRD-OOS-06` | `docs/PRD.md` | Fora de Escopo | Adiar multi-worker e ordenação global e descartar garantia exactly-once | `TRANSCRICAO` | `[09:13] Larissa` |
| `PRD-OOS-07` | `docs/PRD.md` | Fora de Escopo | Adiar endurecimento de permissões (RBAC granular) no CRUD de webhooks | `TRANSCRICAO` | `[09:37] Sofia` |
| `PRD-OOS-08` | `docs/PRD.md` | Fora de Escopo | Excluir lista de itens do pedido (items) do payload para mantê-lo enxuto | `TRANSCRICAO` | `[09:43] Diego` |
| `PRD-FR-01` | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook via POST com customerId, URL HTTPS, status e secret gerada | `TRANSCRICAO` | `[09:31] Marcos` |
| `PRD-FR-02` | `docs/PRD.md` | Requisito Funcional | Listar por cliente (GET), editar (PATCH) e remover (DELETE) webhooks autenticados | `TRANSCRICAO` | `[09:33] Bruno` |
| `PRD-FR-03` | `docs/PRD.md` | Requisito Funcional | Filtrar eventos pelos status assinados no momento da inserção na outbox | `TRANSCRICAO` | `[09:34] Bruno` |
| `PRD-FR-04` | `docs/PRD.md` | Requisito Funcional | Inserir evento na webhook_outbox na mesma transação SQL de changeStatus | `TRANSCRICAO` | `[09:40] Bruno` |
| `PRD-FR-05` | `docs/PRD.md` | Requisito Funcional | Gravar snapshot imutável do payload enxuto no momento da inserção na outbox | `TRANSCRICAO` | `[09:52] Larissa` |
| `PRD-FR-06` | `docs/PRD.md` | Requisito Funcional | Enviar entregas assíncronas com headers X-Event-Id, X-Signature, X-Timestamp e X-Webhook-Id | `TRANSCRICAO` | `[09:44] Diego` |
| `PRD-FR-07` | `docs/PRD.md` | Requisito Funcional | Assinar corpo da requisição com HMAC-SHA256 usando secret por endpoint | `TRANSCRICAO` | `[09:20] Sofia` |
| `PRD-FR-08` | `docs/PRD.md` | Requisito Funcional | Rotacionar secret via API mantendo a anterior válida por grace period de 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| `PRD-FR-09` | `docs/PRD.md` | Requisito Funcional | Retentar entregas com backoff exponencial em 5 tentativas (1m/5m/30m/2h/12h) | `TRANSCRICAO` | `[09:17] Diego` |
| `PRD-FR-10` | `docs/PRD.md` | Requisito Funcional | Mover falhas permanentes para tabela separada webhook_dead_letter com motivo | `TRANSCRICAO` | `[09:18] Diego` |
| `PRD-FR-11` | `docs/PRD.md` | Requisito Funcional | Reprocessar DLQ manualmente via endpoint ADMIN com registro de auditoria | `TRANSCRICAO` | `[09:36] Sofia` |
| `PRD-FR-12` | `docs/PRD.md` | Requisito Funcional | Consultar histórico das últimas 100 entregas via GET /webhooks/:id/deliveries | `TRANSCRICAO` | `[09:34] Marcos` |
| `PRD-NFR-01` | `docs/PRD.md` | Requisito Não Funcional | Entregar notificações em < 10s com polling do worker a cada 2 segundos | `TRANSCRICAO` | `[09:09] Diego` |
| `PRD-NFR-02` | `docs/PRD.md` | Requisito Não Funcional | Aplicar timeout HTTP de 10 segundos por tentativa de entrega | `TRANSCRICAO` | `[09:42] Diego` |
| `PRD-NFR-03` | `docs/PRD.md` | Requisito Não Funcional | Exigir URLs HTTPS (TLS obrigatório) com validação em schema Zod | `TRANSCRICAO` | `[09:23] Sofia` |
| `PRD-NFR-04` | `docs/PRD.md` | Requisito Não Funcional | Limitar tamanho máximo do payload a 64KB, falhando com erro sem truncar | `TRANSCRICAO` | `[09:24] Diego` |
| `PRD-NFR-05` | `docs/PRD.md` | Requisito Não Funcional | Rodar worker em processo Node.js separado da API com PrismaClient próprio | `TRANSCRICAO` | `[09:11] Diego` |
| `PRD-NFR-06` | `docs/PRD.md` | Requisito Não Funcional | Garantir entrega at-least-once e ordenação implícita por order_id em single-worker | `TRANSCRICAO` | `[09:25] Diego` |
| `PRD-NFR-07` | `docs/PRD.md` | Requisito Não Funcional | Reutilizar módulo padrão, AppError (WEBHOOK_*), Pino, Zod e errorMiddleware | `TRANSCRICAO` | `[09:30] Larissa` |
| `PRD-NFR-08` | `docs/PRD.md` | Requisito Não Funcional | Indexar webhook_outbox em status e created_at com leitura em batches pequenos | `TRANSCRICAO` | `[09:08] Diego` |
| `PRD-DEC-01` | `docs/PRD.md` | Decisão | Adotar padrão Transactional Outbox no MySQL existente | `TRANSCRICAO` | `[09:08] Larissa` |
| `PRD-DEC-02` | `docs/PRD.md` | Decisão | Executar worker em processo separado com polling de 2 segundos | `TRANSCRICAO` | `[09:10] Larissa` |
| `PRD-DEC-03` | `docs/PRD.md` | Decisão | Definir 5 tentativas (1m/5m/30m/2h/12h) e DLQ em tabela separada | `TRANSCRICAO` | `[09:17] Larissa` |
| `PRD-DEC-04` | `docs/PRD.md` | Decisão | Assinar com HMAC-SHA256, secret por endpoint e rotação com 24h de graça | `TRANSCRICAO` | `[09:22] Sofia` |
| `PRD-DEC-05` | `docs/PRD.md` | Decisão | Adotar entrega at-least-once com deduplicação pelo cliente via X-Event-Id | `TRANSCRICAO` | `[09:26] Larissa` |
| `PRD-DEC-06` | `docs/PRD.md` | Decisão | Preservar snapshot enxuto e reutilizar integralmente os padrões do OMS | `TRANSCRICAO` | `[09:30] Larissa` |
| `PRD-DEP-01` | `docs/PRD.md` | Dependência | Estender transação de OrderService.changeStatus mantendo máquina de estados | `CODIGO` | `src/modules/orders/order.service.ts` |
| `PRD-DEP-02` | `docs/PRD.md` | Dependência | Criar novas tabelas MySQL via Prisma ORM usando cliente dedicado no worker | `CODIGO` | `prisma/schema.prisma` |
| `PRD-DEP-03` | `docs/PRD.md` | Dependência | Reutilizar middlewares de autenticação, RBAC, validação, erro e logger Pino | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| `PRD-DEP-04` | `docs/PRD.md` | Dependência | Prover runtime e scripts para execução paralela do processo worker Node.js | `CODIGO` | `package.json` |
| `PRD-DEP-05` | `docs/PRD.md` | Dependência | Reservar 2 dias úteis antes do deploy para revisão de segurança da Sofia | `TRANSCRICAO` | `[09:46] Sofia` |
| `PRD-DEP-06` | `docs/PRD.md` | Dependência | Documentar at-least-once e HMAC no portal para adoção dos 3 clientes B2B | `TRANSCRICAO` | `[09:26] Marcos` |
| `PRD-RSK-01` | `docs/PRD.md` | Risco | Risco de churn da Atlas Comercial caso entrega ultrapasse fim do trimestre | `TRANSCRICAO` | `[09:00] Marcos` |
| `PRD-RSK-02` | `docs/PRD.md` | Risco | Risco de vazamento de secret de webhook em logs de aplicação | `TRANSCRICAO` | `[09:22] Diego` |
| `PRD-RSK-03` | `docs/PRD.md` | Risco | Risco de degradação por acúmulo de linhas na tabela webhook_outbox | `TRANSCRICAO` | `[09:07] Bruno` |
| `PRD-RSK-04` | `docs/PRD.md` | Risco | Risco de rajadas de eventos sobrecarregarem receptores sem rate limiting | `TRANSCRICAO` | `[09:38] Diego` |
| `PRD-RSK-05` | `docs/PRD.md` | Risco | Risco de duplicidade ou perda de ordenação global fora de single-worker | `TRANSCRICAO` | `[09:12] Diego` |
| `PRD-RSK-06` | `docs/PRD.md` | Risco | Risco de regressão na transação crítica de OrderService.changeStatus | `CODIGO` | `src/modules/orders/order.service.ts` |
| `PRD-CA-01` | `docs/PRD.md` | Critério de Aceite | CRUD de webhooks funcional rejeitando URLs não HTTPS e gerando secret única | `TRANSCRICAO` | `[09:23] Sofia` |
| `PRD-CA-02` | `docs/PRD.md` | Critério de Aceite | Gravação na outbox atômica com changeStatus e filtrada por status assinado | `TRANSCRICAO` | `[09:40] Bruno` |
| `PRD-CA-03` | `docs/PRD.md` | Critério de Aceite | Worker separado entrega em < 10s com snapshot enxuto e headers padrão | `TRANSCRICAO` | `[09:44] Diego` |
| `PRD-CA-04` | `docs/PRD.md` | Critério de Aceite | Assinatura HMAC-SHA256 válida e rotação mantendo secret antiga por 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| `PRD-CA-05` | `docs/PRD.md` | Critério de Aceite | Payloads maiores que 64KB são rejeitados com erro sem truncamento | `TRANSCRICAO` | `[09:24] Larissa` |
| `PRD-CA-06` | `docs/PRD.md` | Critério de Aceite | Retry 5x (1m/5m/30m/2h/12h) com timeout 10s e envio à DLQ após esgotamento | `TRANSCRICAO` | `[09:17] Larissa` |
| `PRD-CA-07` | `docs/PRD.md` | Critério de Aceite | GET /api/v1/webhooks/:id/deliveries retorna as últimas 100 entregas | `TRANSCRICAO` | `[09:34] Marcos` |
| `PRD-CA-08` | `docs/PRD.md` | Critério de Aceite | Replay de DLQ exige role ADMIN e gera log de auditoria | `TRANSCRICAO` | `[09:36] Larissa` |
| `PRD-CA-09` | `docs/PRD.md` | Critério de Aceite | Erros WEBHOOK_*, logs Pino protegidos e revisão de segurança de 2 dias aprovada | `TRANSCRICAO` | `[09:46] Sofia` |
| `RFC-PROP-01` | `docs/RFC.md` | Proposta | Captura atômica via Transactional Outbox com função pura recebendo tx | `TRANSCRICAO` | `[09:41] Bruno` |
| `RFC-PROP-02` | `docs/RFC.md` | Proposta | Processamento assíncrono em worker isolado (src/worker.ts) em polling de 2s | `TRANSCRICAO` | `[09:11] Larissa` |
| `RFC-PROP-03` | `docs/RFC.md` | Proposta | Entrega at-least-once com X-Event-Id, backoff 5x e DLQ separada com replay ADMIN | `TRANSCRICAO` | `[09:18] Diego` |
| `RFC-PROP-04` | `docs/RFC.md` | Proposta | Segurança via HMAC-SHA256, secret por endpoint, rotação 24h, HTTPS e teto 64KB | `TRANSCRICAO` | `[09:22] Sofia` |
| `RFC-PROP-05` | `docs/RFC.md` | Proposta | Encaixe como módulo src/modules/webhooks/ reutilizando padrões do OMS | `TRANSCRICAO` | `[09:27] Bruno` |
| `RFC-ALT-01` | `docs/RFC.md` | Alternativa Descartada | Descarte de disparo HTTP síncrono em changeStatus por travamento e rollback | `TRANSCRICAO` | `[09:04] Bruno` |
| `RFC-ALT-02` | `docs/RFC.md` | Alternativa Descartada | Descarte de Redis Streams por overengineering e custo de nova infra | `TRANSCRICAO` | `[09:07] Diego` |
| `RFC-ALT-03` | `docs/RFC.md` | Alternativa Descartada | Descarte de triggers no MySQL por ausência de LISTEN/NOTIFY nativo | `TRANSCRICAO` | `[09:09] Diego` |
| `RFC-ALT-04` | `docs/RFC.md` | Alternativa Descartada | Descarte de 3 tentativas (janela curta) e de retry indefinido (acúmulo eterno) | `TRANSCRICAO` | `[09:16] Diego` |
| `RFC-ALT-05` | `docs/RFC.md` | Alternativa Descartada | Descarte de exactly-once e de montagem tardia do payload com items | `TRANSCRICAO` | `[09:25] Diego` |
| `RFC-OPEN-01` | `docs/RFC.md` | Questão em Aberto | Avaliação futura de rate limiting de saída por cliente após observação | `TRANSCRICAO` | `[09:39] Diego` |
| `RFC-OPEN-02` | `docs/RFC.md` | Questão em Aberto | Definição futura da política de arquivamento/expurgo da outbox pós-30 dias | `TRANSCRICAO` | `[09:08] Diego` |
| `RFC-OPEN-03` | `docs/RFC.md` | Questão em Aberto | Estratégia futura de escala multi-worker (particionamento ou lock pessimista) | `TRANSCRICAO` | `[09:13] Diego` |
| `RFC-OPEN-04` | `docs/RFC.md` | Questão em Aberto | Avaliação futura de notificação/fallback por e-mail em falhas consecutivas | `TRANSCRICAO` | `[09:37] Larissa` |
| `RFC-OPEN-05` | `docs/RFC.md` | Questão em Aberto | Endurecimento futuro de RBAC no CRUD e confirmação de evento na criação PENDING | `TRANSCRICAO` | `[09:37] Sofia` |
| `RFC-IMP-01` | `docs/RFC.md` | Impacto | Impacto de leitura/escrita na transação de pedidos e polling no MySQL | `TRANSCRICAO` | `[09:04] Bruno` |
| `RFC-IMP-02` | `docs/RFC.md` | Impacto | Operação e graceful shutdown de segundo processo Node.js além da API HTTP | `CODIGO` | `src/server.ts` |
| `RFC-IMP-03` | `docs/RFC.md` | Impacto | Necessidade de ampliar redactPaths do Pino para proteger secrets e assinaturas | `CODIGO` | `src/shared/logger/index.ts` |
| `RFC-IMP-04` | `docs/RFC.md` | Impacto | Responsabilidade dos clientes pela idempotência via X-Event-Id documentada no portal | `TRANSCRICAO` | `[09:26] Marcos` |
| `FDD-OBJ-01` | `docs/FDD.md` | Objetivo | Inserção atômica via publishWebhookEvent(tx, ...) filtrada e limitada a 64KB | `TRANSCRICAO` | `[09:41] Bruno` |
| `FDD-OBJ-02` | `docs/FDD.md` | Objetivo | Worker isolado em src/worker.ts com polling de 2000ms e latência < 10s | `TRANSCRICAO` | `[09:11] Diego` |
| `FDD-OBJ-03` | `docs/FDD.md` | Objetivo | Entrega at-least-once, timeout 10s, retry 5x, DLQ separada e replay ADMIN | `TRANSCRICAO` | `[09:17] Larissa` |
| `FDD-OBJ-04` | `docs/FDD.md` | Objetivo | Segurança com HMAC-SHA256, secret única, rotação 24h e HTTPS obrigatório | `TRANSCRICAO` | `[09:22] Sofia` |
| `FDD-OBJ-05` | `docs/FDD.md` | Objetivo | Exposição de CRUD, últimas 100 entregas e replay ADMIN sob /api/v1 | `TRANSCRICAO` | `[09:34] Marcos` |
| `FDD-OBJ-06` | `docs/FDD.md` | Objetivo | Reuso de AppError (WEBHOOK_*), errorMiddleware, validate, requireRole e Pino | `TRANSCRICAO` | `[09:30] Larissa` |
| `FDD-FLX-01` | `docs/FDD.md` | Fluxo | Fluxo de criação do evento na webhook_outbox dentro de OrderService.changeStatus | `TRANSCRICAO` | `[09:40] Bruno` |
| `FDD-FLX-02` | `docs/FDD.md` | Fluxo | Fluxo de polling (2s), leitura em batch e envio HTTP pelo webhook.processor.ts | `TRANSCRICAO` | `[09:09] Diego` |
| `FDD-FLX-03` | `docs/FDD.md` | Fluxo | Fluxo de tratamento de falha, incremento de attempts e agendamento do backoff | `TRANSCRICAO` | `[09:17] Diego` |
| `FDD-FLX-04` | `docs/FDD.md` | Fluxo | Fluxo de movimentação para webhook_dead_letter e replay manual ADMIN auditado | `TRANSCRICAO` | `[09:18] Diego` |
| `FDD-FLX-05` | `docs/FDD.md` | Fluxo | Fluxo de rotação de secret mantendo secret anterior válida por 24 horas | `TRANSCRICAO` | `[09:21] Sofia` |
| `FDD-CONT-01` | `docs/FDD.md` | Contrato | Endpoint POST /api/v1/webhooks para cadastro com geração e retorno da secret | `TRANSCRICAO` | `[09:31] Marcos` |
| `FDD-CONT-02` | `docs/FDD.md` | Contrato | Endpoint GET /api/v1/webhooks para listagem paginada por customerId | `TRANSCRICAO` | `[09:33] Bruno` |
| `FDD-CONT-03` | `docs/FDD.md` | Contrato | Endpoint PATCH /api/v1/webhooks/:id para atualização de URL, eventos e status ativo | `TRANSCRICAO` | `[09:33] Bruno` |
| `FDD-CONT-04` | `docs/FDD.md` | Contrato | Endpoint DELETE /api/v1/webhooks/:id para remoção de cadastro | `TRANSCRICAO` | `[09:33] Bruno` |
| `FDD-CONT-05` | `docs/FDD.md` | Contrato | Endpoint POST /api/v1/webhooks/:id/rotate-secret com janela dupla de 24h | `TRANSCRICAO` | `[09:21] Sofia` |
| `FDD-CONT-06` | `docs/FDD.md` | Contrato | Endpoint GET /api/v1/webhooks/:id/deliveries das últimas 100 entregas | `TRANSCRICAO` | `[09:34] Marcos` |
| `FDD-CONT-07` | `docs/FDD.md` | Contrato | Endpoint POST /api/v1/admin/webhooks/dead-letter/:id/replay restrito a ADMIN | `TRANSCRICAO` | `[09:35] Diego` |
| `FDD-CONT-08` | `docs/FDD.md` | Contrato | Contrato outbound POST com headers padrão e payload JSON snake_case sem items | `TRANSCRICAO` | `[09:43] Diego` |
| `FDD-ERR-01` | `docs/FDD.md` | Erro | Código WEBHOOK_NOT_FOUND (404) seguindo padrão de erros do projeto | `TRANSCRICAO` | `[09:28] Bruno` |
| `FDD-ERR-02` | `docs/FDD.md` | Erro | Código WEBHOOK_CUSTOMER_NOT_FOUND (404) para customerId inexistente em customers | `CODIGO` | `prisma/schema.prisma` |
| `FDD-ERR-03` | `docs/FDD.md` | Erro | Código WEBHOOK_DEAD_LETTER_NOT_FOUND (404) quando item DLQ não existe no replay | `TRANSCRICAO` | `[09:18] Diego` |
| `FDD-ERR-04` | `docs/FDD.md` | Erro | Código WEBHOOK_INVALID_URL (400) para URL inválida ou não HTTPS | `TRANSCRICAO` | `[09:28] Bruno` |
| `FDD-ERR-05` | `docs/FDD.md` | Erro | Código WEBHOOK_INVALID_EVENTS (400) para lista de status inválida ou vazia | `TRANSCRICAO` | `[09:33] Marcos` |
| `FDD-ERR-06` | `docs/FDD.md` | Erro | Código WEBHOOK_SECRET_REQUIRED (400) seguindo lista de códigos citada na reunião | `TRANSCRICAO` | `[09:28] Bruno` |
| `FDD-ERR-07` | `docs/FDD.md` | Erro | Código WEBHOOK_PAYLOAD_TOO_LARGE (422) quando snapshot excede 64KB | `TRANSCRICAO` | `[09:24] Larissa` |
| `FDD-ERR-08` | `docs/FDD.md` | Erro | Código WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409) para replay duplicado em DLQ | `TRANSCRICAO` | `[09:35] Diego` |
| `FDD-ERR-09` | `docs/FDD.md` | Erro | Código WEBHOOK_INACTIVE (409) ao tentar replay para webhook inativo | `TRANSCRICAO` | `[09:21] Bruno` |
| `FDD-ERR-10` | `docs/FDD.md` | Erro | Código WEBHOOK_DELIVERY_TIMEOUT para entregas que ultrapassam 10 segundos | `TRANSCRICAO` | `[09:42] Diego` |
| `FDD-ERR-11` | `docs/FDD.md` | Erro | Código WEBHOOK_DELIVERY_FAILED para falhas HTTP ou de rede no disparo | `TRANSCRICAO` | `[09:15] Diego` |
| `FDD-RES-01` | `docs/FDD.md` | Resiliência | Timeout rígido de 10s por requisição HTTP outbound via AbortSignal.timeout | `TRANSCRICAO` | `[09:42] Diego` |
| `FDD-RES-02` | `docs/FDD.md` | Resiliência | Tabela de backoff exponencial em 5 tentativas (1m/5m/30m/2h/12h) antes da DLQ | `TRANSCRICAO` | `[09:17] Diego` |
| `FDD-RES-03` | `docs/FDD.md` | Resiliência | Idempotência via X-Event-Id e recuperação de itens PROCESSING no boot | `TRANSCRICAO` | `[09:25] Diego` |
| `FDD-RES-04` | `docs/FDD.md` | Resiliência | Isolamento de falhas externas e fallback determinístico na tabela DLQ | `TRANSCRICAO` | `[09:18] Diego` |
| `FDD-RES-05` | `docs/FDD.md` | Resiliência | Graceful shutdown no worker replicando tratamento SIGINT/SIGTERM da API | `CODIGO` | `src/server.ts` |
| `FDD-OBS-01` | `docs/FDD.md` | Observabilidade | Métricas de fila, taxa de entrega, latência end-to-end (< 10s) e DLQ | `TRANSCRICAO` | `[09:02] Marcos` |
| `FDD-OBS-02` | `docs/FDD.md` | Observabilidade | Eventos de log Pino padronizados com redaction estendida para secrets | `CODIGO` | `src/shared/logger/index.ts` |
| `FDD-OBS-03` | `docs/FDD.md` | Observabilidade | Correlação ponta a ponta propagando X-Request-Id (req.id) até o worker | `CODIGO` | `src/middlewares/request-logger.middleware.ts` |
| `FDD-INT-01` | `docs/FDD.md` | Integração | Extensão de OrderService.changeStatus chamando publishWebhookEvent na transação tx | `CODIGO` | `src/modules/orders/order.service.ts` |
| `FDD-INT-02` | `docs/FDD.md` | Integração | Reuso de OrderStatus da máquina de estados para validação Zod de eventos | `CODIGO` | `src/modules/orders/order.status.ts` |
| `FDD-INT-03` | `docs/FDD.md` | Integração | Extensão de AppError e classes HTTP base para definir erros WEBHOOK_* | `CODIGO` | `src/shared/errors/app-error.ts` |
| `FDD-INT-04` | `docs/FDD.md` | Integração | Reuso transparente de errorMiddleware para AppError, ZodError e Prisma | `CODIGO` | `src/middlewares/error.middleware.ts` |
| `FDD-INT-05` | `docs/FDD.md` | Integração | Reuso de authenticate no CRUD e requireRole('ADMIN') no replay de DLQ | `CODIGO` | `src/middlewares/auth.middleware.ts` |
| `FDD-INT-06` | `docs/FDD.md` | Integração | Reuso de validate({ body, query, params }) com schemas Zod de webhooks | `CODIGO` | `src/middlewares/validate.middleware.ts` |
| `FDD-INT-07` | `docs/FDD.md` | Integração | Reuso do logger Pino com ampliação de redactPaths e correlação por req.id | `CODIGO` | `src/shared/logger/index.ts` |
| `FDD-INT-08` | `docs/FDD.md` | Integração | Registro de WebhookController e rotas /webhooks sob /api/v1 | `CODIGO` | `src/app.ts` |
| `FDD-INT-09` | `docs/FDD.md` | Integração | Reuso de createPrismaClient() em src/worker.ts com env validado e shutdown | `CODIGO` | `src/config/database.ts` |
| `FDD-INT-10` | `docs/FDD.md` | Integração | Adição de models UUID em prisma/schema.prisma, uso de paginated() e setup de testes | `CODIGO` | `prisma/schema.prisma` |
| `FDD-CA-01` | `docs/FDD.md` | Critério de Aceite | Migração aditiva com PKs UUID Char(36) e índices na webhook_outbox | `TRANSCRICAO` | `[09:51] Larissa` |
| `FDD-CA-02` | `docs/FDD.md` | Critério de Aceite | Persistência atômica e filtrada na outbox com rollback em payload > 64KB | `TRANSCRICAO` | `[09:40] Bruno` |
| `FDD-CA-03` | `docs/FDD.md` | Critério de Aceite | Worker separado com polling 2s, timeout 10s, HMAC e latência < 10s | `TRANSCRICAO` | `[09:11] Larissa` |
| `FDD-CA-04` | `docs/FDD.md` | Critério de Aceite | Payload outbound snake_case sem items e headers padrão completos | `TRANSCRICAO` | `[09:44] Sofia` |
| `FDD-CA-05` | `docs/FDD.md` | Critério de Aceite | Rotação com validade paralela de 24h e omissão de secrets em GET | `TRANSCRICAO` | `[09:21] Sofia` |
| `FDD-CA-06` | `docs/FDD.md` | Critério de Aceite | Backoff 1m/5m/30m/2h/12h, log em webhook_deliveries e envio à DLQ | `TRANSCRICAO` | `[09:17] Larissa` |
| `FDD-CA-07` | `docs/FDD.md` | Critério de Aceite | Limite de 100 entregas no histórico e replay restrito a ADMIN com auditoria | `TRANSCRICAO` | `[09:36] Sofia` |
| `FDD-CA-08` | `docs/FDD.md` | Critério de Aceite | Cobertura em Vitest/Supertest e aprovação na revisão de segurança da Sofia | `CODIGO` | `vitest.config.ts` |
| `FDD-RSK-01` | `docs/FDD.md` | Risco | Divergência entre bytes assinados no HMAC e payload enviado pelo worker | `TRANSCRICAO` | `[09:52] Larissa` |
| `FDD-RSK-02` | `docs/FDD.md` | Risco | Linhas presas em PROCESSING após queda abrupta do processo worker | `CODIGO` | `src/server.ts` |
| `FDD-RSK-03` | `docs/FDD.md` | Risco | Execução acidental de múltiplos workers causando duplicidade ou desordenação | `TRANSCRICAO` | `[09:12] Diego` |
| `FDD-RSK-04` | `docs/FDD.md` | Risco | Respostas HTTP extensas de receptores inflando histórico de entregas | `TRANSCRICAO` | `[09:42] Diego` |
| `FDD-RSK-05` | `docs/FDD.md` | Risco | Exposição de secrets em logs do Pino ou projeções de resposta | `CODIGO` | `src/shared/logger/index.ts` |
| `ADR-001` | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Padrão Transactional Outbox no MySQL existente com snapshot e filtro | `TRANSCRICAO` | `[09:06] Diego` |
| `ADR-002` | `docs/adrs/ADR-002-worker-separado-em-polling.md` | Decisão | Worker em processo Node.js separado com polling a cada 2 segundos | `TRANSCRICAO` | `[09:11] Diego` |
| `ADR-003` | `docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md` | Decisão | Política de 5 retries com backoff exponencial e DLQ em tabela separada | `TRANSCRICAO` | `[09:17] Larissa` |
| `ADR-004` | `docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-de-secret.md` | Decisão | Assinatura HMAC-SHA256, secret por endpoint e rotação com grace period 24h | `TRANSCRICAO` | `[09:22] Sofia` |
| `ADR-005` | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Garantia at-least-once com deduplicação no cliente via X-Event-Id | `TRANSCRICAO` | `[09:26] Larissa` |
| `ADR-006` | `docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md` | Decisão | Reuso integral dos padrões do OMS (AppError, Pino, Zod, Prisma, módulos) | `TRANSCRICAO` | `[09:30] Larissa` |
