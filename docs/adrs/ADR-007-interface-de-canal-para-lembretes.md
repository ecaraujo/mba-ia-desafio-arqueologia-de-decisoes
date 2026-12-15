# ADR-007: Interface `CanalLembrete` para os canais de envio de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:** nenhuma
- **Origem da data:** `contexto/slack/arquitetura.md`, 2020-03-10 10:24; commit `850b301` no mesmo dia

## Contexto e problema

Na mesma conversa em que se decidiu enviar lembretes por SMS ([ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)), Helena pediu: "um dia vai ter WhatsApp, deixa preparado" (`contexto/slack/arquitetura.md`, 2020-03-10 10:22). Até então o job de lembrete enviava e-mail diretamente.

## Fatores de decisão

- Acrescentar SMS sem amarrar o job a um provedor e deixar espaço para WhatsApp (2020-03-10 10:22 a 10:24).
- Manter simples: "por enquanto simples: um canal pra todo mundo, configurado no .env" (Rafael, 10:27).

## Opções consideradas

1. O job chama o provedor de SMS (Twilio) diretamente.
2. O job depende de uma interface de canal, com uma implementação por meio de envio.

**Needs Input:** a opção 1 aparece só implicitamente ("o job não chama o Twilio direto", Rafael, 10:24). As fontes não registram outras alternativas, nem se a escolha de canal por clínica foi avaliada além da pergunta de Juliana (10:25).

## Decisão

Opção escolhida: **interface `CanalLembrete` com `enviar($paciente, $mensagem)`**; "o e-mail vira só uma implementação dela", "o SMS é outra implementação. quando vier whatsapp é só mais uma" (Rafael, 2020-03-10 10:24). Um único canal para todas as clínicas, escolhido no `.env` (10:27). Implementado em `850b301`.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job"; "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12 10:05 a 10:06; ver [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md)).
- Um canal que só registra no log (`LogCanal`) passou a ser usado em desenvolvimento (`8e6ba6a`).

### Negativas

- A escolha do canal era global, sem configuração por clínica (Rafael, 2020-03-10 10:27). Em 2023 a seleção passou a ser uma lista fixa de canais com fallback (`16d93d2`).

## Evidências

- Commits: `850b301` (2020-03-10, interface de canal pros lembretes), `8e6ba6a` (2020-07-08, canal log pros lembretes em dev), `16d93d2` (2023-09-12, whatsapp como canal principal com fallback para sms).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`, `app/Lembretes/Canais/EmailCanal.php` (no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
