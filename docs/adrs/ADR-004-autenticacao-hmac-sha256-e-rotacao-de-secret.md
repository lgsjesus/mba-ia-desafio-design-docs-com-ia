# ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação com Grace Period de 24h

| Campo | Valor |
| --- | --- |
| **ID** | `ADR-004` |
| **Status** | Aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Larissa (Tech Lead), Sofia (Segurança), Diego (Plataforma), Bruno (Pedidos), Marcos (PM) |
| **Origem** | `TRANSCRICAO.md` (`[09:19]–[09:24]`, `[09:44]`, `[09:46]`) |

---

## Status

**Aceito** — Decisão fechada na reunião técnica, sujeita à revisão final de 2 dias úteis pela Engenheira de Segurança antes do deploy em produção.

---

## Contexto

Webhooks outbound enviam dados de pedidos (`order_id`, `order_number`, `status`, `total_cents`, `customer_id`) para URLs fora da infraestrutura do OMS. Os receptores B2B precisam garantir que cada requisição recebida partiu legitimamente da nossa plataforma e não sofreu adulteração em trânsito. Além disso, há histórico de cliente que vazou credencial em log da própria aplicação (`[09:22] Diego`), tornando indispensável isolar o impacto de vazamentos e permitir troca segura de chaves sem interromper entregas.

---

## Decisão

Implementar o modelo de segurança de webhooks baseado em:

1. **Assinatura HMAC-SHA256**: assinar o corpo bruto (*raw body*) da requisição com HMAC-SHA256 e enviar o digest no header **`X-Signature`**, acompanhado de **`X-Timestamp`** e **`X-Webhook-Id`**.
2. **Secret única por endpoint**: gerar automaticamente na criação do webhook uma *secret* criptograficamente aleatória exclusiva para aquele cadastro (nunca compartilhada entre clientes ou endpoints).
3. **Rotação com grace period de 24 horas**: disponibilizar endpoint para rotação de *secret* (`POST /api/v1/webhooks/:id/rotate-secret`) mantendo a *secret* antiga válida em paralelo à nova por **24 horas** para permitir migração sem perda de eventos, expirando automaticamente após esse prazo.
4. **TLS obrigatório e proteção de logs**: exigir URL `https://` via schema Zod (`validate.middleware.ts`) e estender `redactPaths` em `src/shared/logger/index.ts` para censurar campos de *secret* e assinatura.

---

## Alternativas Consideradas

### 1. Secret global única da plataforma para assinar todos os webhooks
- **Prós**: Simplifica armazenamento e dispensa coluna de *secret* por webhook.
- **Contras**: Se a *secret* vazar em um único cliente (ex.: em log de aplicação), toda a plataforma e todos os clientes ficam comprometidos simultaneamente.
- **Motivo do descarte**: Raio de impacto inaceitável (`[09:21] Sofia`).

### 2. Rotação imediata de secret sem período de convivência (grace period)
- **Prós**: Revoga instantaneamente a chave antiga e simplifica a lógica de assinatura.
- **Contras**: Como a troca envolve atualização no sistema do cliente, qualquer diferença de tempo entre gerar a nova *secret* e reconfigurar o receptor causaria rejeição de webhooks válidos.
- **Motivo do descarte**: Necessidade de migração sem *downtime* para os integradores (`[09:21] Sofia`).

### 3. Confiar apenas em HTTPS/TLS sem assinatura HMAC no payload
- **Prós**: Zero lógica criptográfica no *worker* e no cliente.
- **Contras**: HTTPS protege o canal contra interceptação, mas não prova ao endpoint público do cliente quem originou o `POST` (qualquer terceiro que descubra a URL poderia forjar eventos).
- **Motivo do descarte**: Requisito mínimo de autenticidade e integridade ponta a ponta (`[09:19]–[09:20] Sofia`).

---

## Consequências

### Positivas
- **Autenticidade e integridade** garantidas por padrão consolidado de mercado (HMAC-SHA256) com ampla disponibilidade de bibliotecas nos clientes.
- **Contenção de incidentes**: vazamento de uma *secret* afeta apenas o endpoint específico.
- **Rotação sem interrupção**: janela de 24h permite transição coordenada nos sistemas dos clientes.

### Negativas
- Exige armazenar `previousSecret` e `previousSecretExpiresAt` e calcular/enviar assinatura dupla no header `X-Signature` durante as 24 horas de transição.
- Requer disciplina rigorosa de *redaction* de logs no Pino (`src/shared/logger/index.ts`) e validação de bytes exatos no HMAC, demandando **2 dias úteis** de revisão de segurança pela Sofia antes do go-live.

### Trade-off explícito
Aceitamos a **complexidade adicional de gerenciar secrets individuais e dupla validade na janela de 24 horas** em troca de **isolamento de risco por endpoint e rotação segura sem downtime para os clientes B2B**.

---

## Referências
- `src/shared/logger/index.ts` (`redactPaths` no Pino)
- `src/middlewares/validate.middleware.ts` (validação Zod de URL HTTPS)
- `docs/RFC.md` (`RFC-PROP-04`, `RFC-IMP-03`)
- `docs/FDD.md` (`FDD-FLX-05`, `FDD-CONT-05`, `FDD-CONT-08`, `FDD-OBS-02`)
