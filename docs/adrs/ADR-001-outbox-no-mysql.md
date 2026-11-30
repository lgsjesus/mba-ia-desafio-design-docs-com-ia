# ADR-001: Padrão Transactional Outbox no MySQL

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-001` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:03]–[09:08]`, `[09:33]–[09:34]`, `[09:40]–[09:41]`, `[09:50]–[09:52]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica para implementação da feature de Sistema de Webhooks de Notificação de Pedidos.

---

## Contexto

No `order-management-api`, a transição de status de pedidos ocorre no método `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) dentro de uma transação SQL (`this.prisma.$transaction`), que atualiza `orders`, grava o histórico em `order_status_history` e debita ou repõe `stockQuantity` em `products` (`prisma/schema.prisma`).

Com a demanda de três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) por notificações em tempo real (`< 10s`), surgiu a necessidade de emitir eventos externos de mudança de status garantindo consistência transacional (nenhum pedido muda de status sem gerar seu evento, e nenhum evento é emitido se a transação sofrer *rollback*), sem degradar o tempo de resposta da API e sem sobrecarregar um time pequeno com nova infraestrutura distribuída.

---

## Decisão

Adotar o padrão **Transactional Outbox no MySQL 8.0 existente**:

1. Criar a tabela `webhook_outbox` no mesmo banco MySQL gerenciado pelo Prisma (`prisma/schema.prisma`), com chave primária **UUID (`Char(36)`)** seguindo o padrão das demais entidades do projeto.
2. Inserir os eventos na `webhook_outbox` **dentro da mesma transação SQL (`tx`)** de `OrderService.changeStatus`, por meio de uma função pura dedicada (`publishWebhookEvent(tx, order, fromStatus, toStatus)`).
3. Aplicar a **filtragem por lista de `OrderStatus` assinados já na inserção**: se nenhum webhook ativo do `customerId` monitorar o `toStatus`, nenhuma linha é inserida na *outbox*.
4. Gravar o payload enxuto como **snapshot imutável** já renderizado na inserção (sem `items`, teto de 64KB), garantindo que alterações posteriores no pedido não distorçam o estado do evento.
5. Indexar `webhook_outbox` por `status` e `created_at` para permitir leituras rápidas em lotes pequenos apenas de registros pendentes.

---

## Alternativas Consideradas

### 1. Disparo HTTP síncrono dentro de `OrderService.changeStatus`
- **Prós**: Implementação imediata sem tabelas adicionais ou processo consumidor.
- **Contras**: Receptores externos lentos bloqueariam a transação SQL de pedidos e estoque, travando outros pedidos; em caso de indisponibilidade do cliente, não seria aceitável reverter (*rollback*) uma mudança legítima de status (ex.: pedido pago).
- **Motivo do descarte**: Risco inaceitável de indisponibilidade e inconsistência transacional (`[09:03]–[09:06] Bruno e Diego`).

### 2. Broker / fila externa com Redis Streams
- **Prós**: Baixa latência e infraestrutura dedicada de *streaming*.
- **Contras**: Exigiria provisionar, monitorar e manter nova infraestrutura (Redis Cluster) para um time pequeno, além de continuar exigindo coordenação contra falhas de escrita dupla entre MySQL e Redis.
- **Motivo do descarte**: Considerada *overengineering* para o contexto atual (`[09:07] Larissa e Diego`).

### 3. Armazenar apenas `order_id` na outbox e montar o payload no momento do envio
- **Prós**: Menor uso de armazenamento na linha da `webhook_outbox`.
- **Contras**: Se o pedido sofrer novas alterações antes do envio pelo *worker*, o payload montado tardiamente refletiria um estado diferente daquele que originou a transição.
- **Motivo do descarte**: Optou-se por *snapshot* imutável na inserção para preservar fielmente o contexto histórico da transição (`[09:51]–[09:52] Bruno, Larissa e Diego`).

---

## Consequências

### Positivas
- Garantia forte de **atomicidade**: commit ou *rollback* conjunto entre `orders`, `order_status_history`, `products` e `webhook_outbox`.
- **Zero nova infraestrutura** além do MySQL 8.0 já provisionado em `docker-compose.yml`.
- Redução de volume na tabela por meio da filtragem de status já na inserção.
- Fidelidade histórica dos eventos garantida pelo *snapshot* no momento da transição.

### Negativas
- Aumento no crescimento da tabela `webhook_outbox` no MySQL ao longo do tempo (arquivamento/expurgo após ~30 dias ficou explicitamente fora desta fase).
- Pequeno acréscimo de leitura/escrita dentro da transação de `OrderService.changeStatus` (consulta de webhooks ativos + `insert`).

### Trade-off explícito
Assumimos usar o **MySQL relacional como fila transacional (Outbox)** e manter o histórico em *snapshot* na tabela — aceitando maior uso de armazenamento e a necessidade futura de rotina de arquivamento — em troca de **atomicidade SQL garantida e simplicidade operacional sem novos serviços de mensageria**.

---

## Referências
- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`)
- `prisma/schema.prisma` (`Order`, `OrderStatusHistory`, padrão UUID `Char(36)`)
- `docker-compose.yml` (MySQL 8.0)
- `docs/RFC.md` (`RFC-PROP-01`, `RFC-ALT-01`, `RFC-ALT-02`, `RFC-ALT-05`)
- `docs/FDD.md` (`FDD-FLX-01`, `FDD-INT-01`)
