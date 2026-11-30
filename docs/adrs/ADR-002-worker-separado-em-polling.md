# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-002` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Sofia (Segurança), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:02]`, `[09:08]–[09:13]`, `[09:28]–[09:30]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica para consumo e despacho dos eventos da `webhook_outbox`.

---

## Contexto

Com os eventos gravados na tabela `webhook_outbox` do MySQL (`ADR-001`), é necessário um mecanismo consumidor que realize os disparos HTTPS atendendo à expectativa de "tempo real" definida pelos clientes B2B como **latência abaixo de 10 segundos**.

Atualmente, a aplicação possui apenas um entrypoint HTTP em `src/server.ts` conectado ao banco via `src/config/database.ts`. Além disso, o MySQL 8.0 não dispõe de um mecanismo nativo de pub/sub para processos externos como o `LISTEN/NOTIFY` do PostgreSQL.

---

## Decisão

Executar o consumidor da *outbox* como um **processo Node.js separado** da API HTTP, operando com **polling a cada 2 segundos**:

1. Criar o novo entrypoint `src/worker.ts` (exposto via script `npm run worker`) com a lógica de processamento encapsulada no módulo (`src/modules/webhooks/webhook.processor.ts`).
2. Abrir uma **instância independente de `PrismaClient`** usando `createPrismaClient()` (`src/config/database.ts`) apontando para a mesma `DATABASE_URL` do processo da API.
3. Ler lotes pequenos de eventos `PENDING` ordenados por `created_at` a cada **2.000 ms**, garantindo atendimento ao SLA `< 10s` mesmo no pior caso de espera de ciclo.
4. Operar inicialmente em modo **single-worker**, garantindo ordenação implícita por `order_id` (sem garantia de ordenação global documentada como limitação conhecida).

---

## Alternativas Consideradas

### 1. Executar o worker dentro do mesmo processo da API (`src/server.ts`)
- **Prós**: Menos um processo para subir e monitorar em deploy.
- **Contras**: Qualquer reinício, deploy ou travamento da API HTTP derruba ou atrasa o processamento dos webhooks, além de misturar carga de *polling* e HTTP de saída com o atendimento das rotas da API.
- **Motivo do descarte**: Risco operacional de acoplar disponibilidade do *worker* ao servidor HTTP (`[09:11] Diego e Larissa`).

### 2. Acionamento reativo via Triggers no MySQL
- **Prós**: Teoricamente reduziria a latência para próximo de zero sem *polling* periódico.
- **Contras**: Triggers no MySQL executam apenas SQL e não notificam processos externos nativamente como `LISTEN/NOTIFY` no Postgres; avisar o *worker* exigiria gambiarras frágeis como escrita em arquivo ou chamadas externas a partir do banco.
- **Motivo do descarte**: Complexidade e fragilidade técnica desnecessárias frente ao polling de 2s (`[09:09] Bruno e Diego`).

### 3. Múltiplos workers em paralelo com particionamento por `order_id` ou lock pessimista
- **Prós**: Maior vazão horizontal imediata.
- **Contras**: Introduz complexidade de coordenação concorrente e risco de quebra de ordenação por pedido desde a primeira entrega, sem demanda de volume atual que justifique.
- **Motivo do descarte**: Adiado para escala futura quando houver necessidade comprovada (`[09:12]–[09:13] Diego e Larissa`).

---

## Consequências

### Positivas
- **Isolamento de falhas e reinícios**: deploys ou quedas da API HTTP não interrompem o despacho de webhooks (e vice-versa).
- **Latência previsível**: ciclo de 2 segundos atende confortavelmente ao limite de `< 10s` acordado com o negócio.
- **Ordenação implícita por `order_id`**: garantida naturalmente pela leitura ordenada por `created_at` em modo *single-worker*.
- **Simplicidade de banco**: sem triggers, extensões proprietárias ou locks distribuídos no lançamento.

### Negativas
- **Latência mínima de até 2 segundos** no pior caso entre o commit e a coleta do evento.
- **Carga leve contínua de leitura** no MySQL (uma query indexada a cada 2s mesmo em ociosidade).
- **Novo processo operacional** para gerenciar (*start*, *health*, *graceful shutdown*) ao lado de `src/server.ts`.
- **Limitação de escala**: sem paralelismo horizontal até que particionamento por `order_id` ou lock pessimista seja implementado.

### Trade-off explícito
Aceitamos o **piso de latência de até 2 segundos**, a execução em **single-worker** e a operação de um segundo processo Node.js em troca de **isolamento de falhas em relação à API, preservação de ordem por pedido e ausência de infraestrutura adicional ou artifícios em triggers MySQL**.

---

## Referências
- `src/server.ts` (padrão de bootstrap e *graceful shutdown*)
- `src/config/database.ts` (`createPrismaClient`)
- `tsconfig.build.json` (compilação automática de `src/**/*.ts`)
- `docs/RFC.md` (`RFC-PROP-02`, `RFC-ALT-03`, `RFC-OPEN-03`, `RFC-IMP-02`)
- `docs/FDD.md` (`FDD-FLX-02`, `FDD-INT-09`)
