# ADR-016: WhatsApp pela Cloud API da Meta como canal principal de lembrete, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)
  - depends on [ADR-007](ADR-007-interface-de-canal-para-lembretes.md)
- **Origem da data:** `contexto/slack/geral.md`, 2023-09-12 10:00; commit `16d93d2` no mesmo dia

## Contexto e problema

Desde 2020 as clínicas pediam WhatsApp, que na época foi considerado "bem burocrático" ([ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)). Em julho e agosto de 2023, um piloto em 40 clínicas mediu a queda das faltas de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12 10:02).

## Fatores de decisão

- Faltas: "o SMS é o 18% do piloto" (Rafael, 10:18).
- Custo e leitura: o SMS "é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael, 10:18).
- Não ter mais um intermediário com dado de paciente (Juliana, 10:24).
- Consentimento do paciente: WhatsApp só com `aceita_whatsapp` marcado (Rafael, 10:01).

## Opções consideradas

1. Continuar só com SMS.
2. WhatsApp por meio de um BSP (provedor de soluções de negócio).
3. WhatsApp direto pela Cloud API da Meta.

## Decisão

Opção escolhida: **WhatsApp pela Cloud API da Meta como canal principal em todas as clínicas, com SMS como fallback** (Rafael, 2023-09-12 10:00). O WhatsApp só é usado para pacientes com `aceita_whatsapp`; "sem aceite, ou se a mensagem falhar, sai SMS como antes" (10:01). A Cloud API direta "ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael, 10:25).

Opções descartadas:
- **(1):** caro por mensagem e menos lido; foi o canal com 18% de faltas no piloto (Rafael, 10:18).
- **(2):** "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana, 10:24).

Esta decisão **emenda** a [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md): o SMS pelo Twilio continua, mas deixa de ser o canal único e passa a ser o fallback. Ela usa a interface da [ADR-007](ADR-007-interface-de-canal-para-lembretes.md): "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms" (Marcos, 10:05).

Implementação:
- canal de WhatsApp (`174d1ba`);
- opt-in no cadastro do paciente (`e1dc55f`);
- `CanalComFallback` e `FabricaDeCanais`, com `config/lembretes.php` passando de um canal (`'canal' => env('LEMBRETES_CANAL', 'sms')`) para a lista `['whatsapp', 'sms']` (`16d93d2`).

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto (Rafael, 10:02).
- Quase sem mudança no job de envio (Marcos, 10:05).

### Negativas

- Duas integrações externas de mensagem para manter (`app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`).
- Dependência de um template aprovado no gerenciador da Meta (Rafael, 10:25; `WHATSAPP_TEMPLATE` no `.env.example`).
- O aceite ficou disponível só no cadastro pelo painel; "no app entra na próxima versão" (Beatriz, 10:09).
- O canal de e-mail deixou de fazer parte da configuração. A classe `EmailCanal` foi removida depois, em `5b4aca3` (2023-12-05), sem rastro de discussão.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal de whatsapp pela cloud api), `e1dc55f` (2023-09-06, opt-in de whatsapp no cadastro do paciente), `16d93d2` (2023-09-12, whatsapp como canal principal com fallback para sms), `0e38e8f` (2023-09-19, testes do fallback dos canais de lembrete), `5b4aca3` (2023-12-05, remove canal de e-mail dos lembretes).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
