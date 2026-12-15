# ADR-006: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2020-02-12 10:25 ("fechado: redis + worker dedicado"); commit `e4cf1d5` no mesmo dia

## Contexto e problema

Pacientes recebiam o lembrete duas ou três vezes. O `lembretes:enviar` levava 14 minutos e o cron o chamava a cada 10, então duas execuções pegavam os mesmos agendamentos; o envio era síncrono, com uma conexão SMTP por e-mail (`contexto/slack/arquitetura.md`, 2020-02-11 09:14 a 09:22). Ver [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md).

## Fatores de decisão

- Resolver a duplicação **e** o tempo de execução: o `withoutOverlapping` sozinho "resolve a duplicação, não o tempo" (Juliana, 2020-02-11 09:31).
- Não aumentar a carga do Postgres, "que já fica apertado na VPS de tarde" (Rafael, 2020-02-12 10:15).
- Não abrir conta na AWS "só pra ter fila" (Rafael, 2020-02-12 10:19).

## Opções consideradas

1. Só `withoutOverlapping` no agendamento do comando.
2. Fila com driver `database`.
3. Fila no Amazon SQS.
4. Fila no Redis, com worker em contêiner separado.

## Decisão

Opção escolhida: **Redis + worker dedicado** (Rafael, 2020-02-12 10:25). O comando passa a se chamar `lembretes:enfileirar`, "só seleciona o que tem que sair e despacha um job por lembrete"; o job é `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá" (2020-02-12 10:25 a 10:26). O `withoutOverlapping` entra junto (2020-02-11 09:33), e uma trava no cache por agendamento evita despachar o mesmo lembrete duas vezes (2020-02-12 10:28 a 10:29).

Opções descartadas:
- (1) atrasa os lembretes: "a execução seguinte só pula" (Juliana, 2020-02-11 09:31);
- (2) "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres", e havia "a dúvida de em qual schema essa tabela ficaria" (Rafael, 2020-02-12 10:15 a 10:16);
- (3) "a gente nem tá na aws" (Juliana, 2020-02-12 10:18); "se um dia a gente for pra lá a gente revê" (Rafael, 10:19).

## Consequências

### Positivas

- Depois do deploy, o enfileiramento passou a rodar em 3 segundos e não houve mais reclamação de duplicados (`contexto/slack/arquitetura.md`, 2020-02-17 11:20 e 2020-02-18 09:05).
- No incidente de 2022-04-12, "os jobs de lembrete ficaram no Redis e puderam ser reprocessados" (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou").
- O Redis passou a ser reaproveitado para sessões ([ADR-013](ADR-013-sessoes-no-redis.md)).

### Negativas

- Mais dois componentes para operar: Redis e worker, este reiniciado por supervisor na VPS (`contexto/slack/arquitetura.md`, 2020-02-17 09:40).
- Em 2024-03-11, com o provedor de SMS instável, o timeout do job (120 s) era maior que o do worker (60 s); o worker matava o job, que voltava para a fila e às vezes reenviava o SMS. Os parâmetros foram ajustados em `83763e2` (`contexto/slack/arquitetura.md`, 2024-03-12).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, redis e worker no docker-compose), `2fb26b9` (2020-02-13, job de envio do lembrete), `d79772d` (2020-02-17, lembretes:enviar vira lembretes:enfileirar), `6252025` (2020-02-19, tabela de failed jobs), `8142e75` (2020-02-27, evita lembrete duplicado na fila), `83763e2` (2024-03-12, ajusta timeout, tries e backoff dos jobs).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18, 2024-03-12), `docs/postmortems/2022-04-12-deploy-travado.md`.
