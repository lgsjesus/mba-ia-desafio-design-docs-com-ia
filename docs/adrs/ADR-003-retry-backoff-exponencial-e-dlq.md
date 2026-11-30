# ADR-003: Política de Retry com Backoff Exponencial e Dead Letter Queue (DLQ) Separada

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-003` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:14]–[09:19]`, `[09:35]–[09:36]`, `[09:42]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica para tratamento de falhas transitórias e permanentes de entrega.

---

## Contexto

Entregas HTTP para sistemas externos de clientes B2B estão sujeitas a falhas transitórias de rede, lentidão acima de 10 segundos e janelas de manutenção — com histórico real de clientes ficando indisponíveis por até **2 horas** em manutenção planejada (`[09:16] Diego`). Ao mesmo tempo, endpoints permanentemente desativados não podem manter registros retentando indefinidamente na tabela principal de processamento.

---

## Decisão

Adotar uma política combinada de **timeout rígido, retry com backoff exponencial limitado e DLQ em tabela separada**:

1. Aplicar **timeout HTTP de 10 segundos** por tentativa de entrega.
2. Configurar **teto de 5 tentativas** com progressão exponencial: **`1 minuto`, `5 minutos`, `30 minutos`, `2 horas` e `12 horas`** (janela total próxima a **15 horas**).
3. Esgotadas as 5 tentativas sem sucesso HTTP `2xx`, considerar falha permanente e mover o registro para a tabela separada **`webhook_dead_letter`**, preservando `payload`, motivo da falha e timestamp.
4. Disponibilizar reprocessamento manual via **`POST /api/v1/admin/webhooks/dead-letter/:id/replay`**, recolocando o evento na `webhook_outbox` como `PENDING`, protegido por **`requireRole('ADMIN')`** (`src/middlewares/auth.middleware.ts`) e com log de auditoria obrigatório via Pino (`src/shared/logger/index.ts`).

---

## Alternativas Consideradas

### 1. Limite agressivo de 3 tentativas
- **Prós**: Falhas permanentes são encerradas mais rapidamente.
- **Contras**: As 3 tentativas se esgotariam em ~30 minutos, derrubando eventos durante manutenções planejadas de 2 horas já observadas em clientes reais.
- **Motivo do descarte**: Janela insuficiente para a realidade operacional dos clientes (`[09:16] Bruno e Diego`).

### 2. Retry indefinido com backoff exponencial
- **Prós**: Nunca move eventos para estado terminal de falha automática.
- **Contras**: Se um cliente desativar seu servidor ou cancelar a integração sem remover o webhook, eventos continuariam pendurados e consumindo ciclos para sempre.
- **Motivo do descarte**: Acúmulo infinito de eventos zumbis (`[09:15] Diego`).

### 3. Manter falhas permanentes apenas como `status = 'FAILED'` na própria `webhook_outbox`
- **Prós**: Evita criar uma nova tabela (`webhook_dead_letter`).
- **Contras**: Mistura histórico de falhas permanentes com a fila ativa de processamento e dificulta isolar evidências de debug e auditoria de replay.
- **Motivo do descarte**: Preferiu-se manter a `webhook_outbox` enxuta e isolar evidências para debug e replay em tabela própria (`[09:17]–[09:18] Larissa e Diego`).

---

## Consequências

### Positivas
- Absorve indisponibilidades de até **~15 horas** sem intervenção humana.
- Mantém a tabela principal `webhook_outbox` limpa e performática para o *polling*.
- Preserva evidência completa na `webhook_dead_letter` para diagnóstico e replay seguro apenas por administradores (`ADMIN`).

### Negativas
- Exige manter uma tabela adicional (`webhook_dead_letter`) e um endpoint administrativo dedicado.
- Clientes fora do ar por mais de ~15 horas dependem de intervenção manual de um usuário `ADMIN` para replay.
- Ausência de alerta automático por e-mail quando eventos caem em DLQ nesta fase (explicitamente adiado).

### Trade-off explícito
Limitamos o retry automático a **5 tentativas (~15h)** com movimentação para uma **tabela DLQ separada e replay manual `ADMIN`** em troca de **não acumular eventos infinitamente na outbox e manter governança auditada sobre reprocessamentos**.

---

## Referências
- `src/middlewares/auth.middleware.ts` (`requireRole('ADMIN')`)
- `src/shared/logger/index.ts` (`logger` para auditoria do replay)
- `docs/RFC.md` (`RFC-PROP-03`, `RFC-ALT-04`, `RFC-OPEN-04`)
- `docs/FDD.md` (`FDD-FLX-03`, `FDD-FLX-04`, `FDD-CONT-07`, `FDD-RES-02`)
