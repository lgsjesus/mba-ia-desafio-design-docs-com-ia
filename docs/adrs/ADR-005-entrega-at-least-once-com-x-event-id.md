# ADR-005: Garantia de Entrega at-least-once com Deduplicação via X-Event-Id

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-005` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:24]–[09:26]`, `[09:44]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica para a semântica formal de entrega de eventos aos receptores.

---

## Contexto

Em entregas HTTP assíncronas com timeout de 10 segundos, retentativas automáticas (`ADR-003`) e eventual reinício do *worker* (`ADR-002`), pode ocorrer de o cliente processar um evento com sucesso, mas a resposta HTTP `200` não chegar ao *worker* antes do timeout ou queda do processo. Nesse cenário, o *worker* reenviará o evento, fazendo com que o receptor o receba mais de uma vez. É necessário definir a garantia de entrega que o OMS oferece e como os clientes devem tratá-la.

---

## Decisão

Adotar garantia formal de entrega **`at-least-once`** acompanhada de identificador único de idempotência:

1. Gerar um UUID v4 único (`eventId`, via biblioteca `uuid` já presente em `package.json`) no momento em que o evento é inserido na `webhook_outbox`.
2. Enviar esse identificador no header HTTP **`X-Event-Id`** (e no campo `event_id` do payload JSON), preservando o **mesmo UUID** ao longo de todas as retentativas e em eventuais replays manuais da DLQ.
3. Documentar explicitamente no portal de desenvolvedor (sob responsabilidade do PM Marcos) que os clientes devem usar `X-Event-Id` para **deduplicação idempotente** do lado receptor.

---

## Alternativas Consideradas

### 1. Garantia `exactly-once` ponta a ponta
- **Prós**: O cliente não precisaria implementar lógica de deduplicação no receptor.
- **Contras**: Em HTTP distribuído sobre a internet, garantir `exactly-once` real exigiria protocolo de coordenação/confirmação transacional bilateral entre o OMS e o servidor de cada cliente, elevando drasticamente a complexidade e fragilidade da integração.
- **Motivo do descarte**: Complexidade desproporcional frente ao padrão consolidado de mercado (Stripe, GitHub) onde `at-least-once` + `event_id` resolve 99% dos casos (`[09:25] Diego`).

### 2. Entrega `at-most-once` (tentativa única sem retry)
- **Prós**: Nunca entrega o mesmo evento duas vezes.
- **Contras**: Qualquer oscilação momentânea de rede, timeout ou manutenção do receptor resultaria em perda definitiva da notificação de mudança de status.
- **Motivo do descarte**: Incompatível com a confiabilidade exigida pelos clientes B2B.

---

## Consequências

### Positivas
- **Confiabilidade alta**: nenhum evento é descartado silenciosamente por falhas de rede ou respostas perdidas após timeout.
- **Alinhamento ao padrão de mercado**: comportamento familiar para integradores (similar a Stripe e GitHub).
- **Simplicidade no emissor**: o *worker* precisa apenas preservar o `eventId` original na `webhook_outbox` e `webhook_dead_letter`.

### Negativas
- **Responsabilidade transferida ao cliente**: o receptor precisa armazenar/verificar `X-Event-Id` já processados para evitar efeitos colaterais duplicados (`[09:25] Sofia`).
- Exige esforço claro de documentação no portal de desenvolvedor para evitar erros de integração nos clientes.

### Trade-off explícito
Optamos por **transferir a deduplicação para o receptor via `X-Event-Id` (`at-least-once`)** em troca de **eliminar a complexidade inviável de coordenação distribuída `exactly-once` e garantir que eventos não se percam em falhas transitórias**.

---

## Referências
- `package.json` (dependência `uuid` `11.0.3` já utilizada no projeto)
- `docs/PRD.md` (`PRD-NFR-06`, `PRD-DEP-06`)
- `docs/RFC.md` (`RFC-PROP-03`, `RFC-ALT-05`, `RFC-IMP-04`)
- `docs/FDD.md` (`FDD-CONT-08`, `FDD-RES-03`)
