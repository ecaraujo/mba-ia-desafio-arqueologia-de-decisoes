# ADR-008: SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-de-canal-para-lembretes.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2020-03-10 10:15 ("vamos de SMS")

## Contexto e problema

Helena conversou com seis clínicas e todas relataram que "paciente não lê e-mail"; a Odonto Vila Mariana mediu faltas de 22% em fevereiro de 2020 (`contexto/slack/arquitetura.md`, 2020-03-10 10:02 a 10:03). As clínicas pediam SMS e, muitas, WhatsApp (10:06).

## Fatores de decisão

- Reduzir faltas: "ficar só no e-mail não resolve as faltas" (Rafael, 10:15).
- Entregar rápido: "sms dá pra fazer rápido" (Juliana, 10:10).
- Não construir infraestrutura própria: "provedor externo, não vou inventar nada" (Rafael, 10:18).

## Opções consideradas

1. Continuar só no e-mail, mudando texto e horário (por exemplo, 24 h e 2 h antes).
2. WhatsApp.
3. SMS por provedor externo (Twilio).

**Needs Input:** as fontes não registram se outros provedores de SMS foram avaliados; só que o Twilio foi olhado e escolhido.

## Decisão

Opção escolhida: **SMS pelo Twilio** ("API simples e tem número brasileiro", Rafael, 10:18), plugado sobre a interface de [ADR-007](ADR-007-interface-de-canal-para-lembretes.md) (10:30). Implementado em `8aad430` e configurado pelo `.env` em `ecca671`; em produção primeiro nas três parceiras, em 2020-03-16 (11:45).

Opções descartadas:
- (1) "acho que não resolve. o paciente não abre o e-mail, não é questão de horário" (Helena, 10:14), com a concordância de Rafael (10:15);
- (2) "whatsapp oficial hoje é bem burocrático" (Juliana, 10:10).

## Consequências

### Positivas

- O SMS foi o canal único até 2023 e, desde então, é o fallback do WhatsApp ([ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).

### Negativas

- Custo por mensagem ("uns centavos", Marcos, 2020-03-11 14:15); em 2023, "é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael, `contexto/slack/geral.md`, 2023-09-12 10:18).
- Dependência de provedor externo: em 2024-03-11 o Twilio ficou instável, com jobs presos e SMS repetidos (`contexto/slack/arquitetura.md`, 2024-03-12 09:50 a 09:52).
- Telefones sem DDD exigiram correção (`13eb367`).

## Evidências

- Commits: `8aad430` (2020-03-12, canal de sms (twilio)), `ecca671` (2020-03-16, config dos lembretes no env), `13eb367` (2020-09-09, corrige telefone sem ddd no sms), `16d93d2` (2023-09-12, whatsapp como canal principal com fallback para sms).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10, 2020-03-11, 2020-03-16, 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
