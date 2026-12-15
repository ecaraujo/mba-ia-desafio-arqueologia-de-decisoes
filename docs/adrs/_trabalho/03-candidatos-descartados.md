# Candidatos avaliados que não viram ADR

O índice (`docs/adrs/README.md`) precisa listar **pelo menos 4**, cada um com evidência
(hash ou rastro) e justificativa pela **regra dos 3 Es**: a decisão precisa ser
**estrutural**, **evidente** e **estável**. Se falhar em um E, fica de fora.

> Use as definições do curso (capítulo 5, aula 8). A leitura operacional abaixo é só um
> apoio. Ajuste-a se o material do curso disser outra coisa.
> - **Estrutural**: muda a forma do sistema (componentes, containers, dados, contratos, integrações), não só código interno, ferramenta de dev ou parâmetro.
> - **Evidente**: dá para identificar que houve uma escolha entre alternativas e o que ela mudou.
> - **Estável**: foi adotada para durar (não é experimento, correção pontual ou ajuste fino).

Regra crítica do critério de aceite: **nenhuma ADR, em nenhum status**, pode registrar um
caso que não é matéria de ADR. Ou seja, nada de ADR `Rejected` para a POC do Meilisearch.

## Lista recomendada (inclua pelo menos os 6 primeiros)

| # | Candidato | Evidência | E que falha | Justificativa |
|---|-----------|-----------|-------------|---------------|
| 1 | POC de busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `c99efbb`, `307e564`, `a9de541`; Slack #geral 2023-05-09 a 2023-06-06 | **Estável** | Teste com prazo de duas semanas ("é teste. duas semanas e a gente decide"), revertido por completo. Experimento, não decisão adotada. O sistema voltou ao estado anterior. |
| 2 | Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; Slack #geral 2023-01-10 | **Estrutural** | Ferramenta de formatação de código do time; não muda componente, dado, contrato ou integração do sistema. |
| 3 | Ajuste de `timeout`, `tries` e `backoff` do job de lembrete e do worker | `83763e2`; Slack #arquitetura 2024-03-12 | **Estrutural** / **Estável** | Ajuste fino de parâmetros dentro da decisão da fila (ADR-006); correção operacional após instabilidade do Twilio. |
| 4 | Upgrades de framework e de versões (Laravel 6/8/9/10, PHP 7.4/8.0/8.1/8.2; Postgres 13/15/16; Redis 7) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `ea99585`, `3962b4f`, `c83bd4a` | **Evidente** | Manutenção de versão dentro de escolhas já registradas (ADR-001, ADR-002); não há escolha entre alternativas. "a api não mudou nada pra fora… só dependência" (Slack 2023-07-05). |
| 5 | Correção do fuso horário dos lembretes ("agora" calculado em PHP no fuso da clínica) | `81c9949`; Slack #geral 2022-11-08 | **Estável** / **Estrutural** | Hotfix de bug introduzido na reescrita do comando; não há escolha arquitetural. |
| 6 | Remoção do canal de e-mail dos lembretes | `5b4aca3` | **Evidente** | Remoção de código sem uso: desde `16d93d2` a configuração só lista `whatsapp` e `sms`. A escolha de canais está nas ADR-008 e ADR-016; o commit é limpeza, sem rastro de discussão. |
| 7 | "Próximos passos" do `docs/ARQUITETURA.md` (app React Native com API GraphQL; agenda como microsserviço em 2020) | `fd9a487`, `dd800dc`; `docs/ARQUITETURA.md` | **Evidente** / **Estável** | Intenção registrada em 2019 que nunca foi executada nem decidida; o código mostra o contrário (monólito, REST). |
| 8 | Extração do serviço `App\Agenda\Disponibilidade` | `e3b2252`, `a09664a`, `8cd4f7d` | **Estrutural** | Refatoração interna do monólito (organização de código), sem efeito em containers, dados ou contratos. |
| 9 | Regras de processo de deploy (sem deploy na sexta, congelamento de fim de ano, janela fora do horário comercial) | Slack #arquitetura 2020-02-14, 2020-11-27, 2022-12-15; Slack #geral 2024-12-13; postmortem 2022-04-12 (ações) | **Estrutural** | Processo de time, não arquitetura do sistema. |
| 10 | Convenção de nomes de branch (`feat/`, `fix/`) | Slack #arquitetura 2021-07-14 | **Estrutural** / **Estável** | Convenção de time, seguida de forma irregular ("ninguém segue muito"). |
| 11 | Entrypoint do contêiner aguarda o Postgres e roda migrate/seed; remoção do mailhog; imagens com tag fixa | `eff7ee9`, `9ca4b39`, `989d7cc`; Slack #arquitetura 2025-03-11 | **Estrutural** | Ergonomia do ambiente de desenvolvimento. |
| 12 | Versionar o `composer.lock` | `40d1dc9`; Slack #arquitetura 2023-07-05 | **Estrutural** | Prática de build e dependências, sem impacto na arquitetura. |
| 13 | `tenants:migrate` com progresso e tempo por schema | `6d40f5d`, `d2bbdab`; postmortem 2022-04-12 (ação) | **Estável** / **Estrutural** | Melhoria de log de uma ferramenta que deixou de existir com a ADR-015. |

Se a reserva de `02-mapa-de-decisoes.md` não virar ADR, acrescente:

| # | Candidato | Evidência | E que falha | Justificativa |
|---|-----------|-----------|-------------|---------------|
| 14 | Sentry para rastreamento de erros | `2bc64ae`, `4e03756`; postmortem 2022-04-12 | **Evidente** | Adoção de ferramenta de observabilidade sem rastro de escolha entre alternativas. Fica no HLD (Observabilidade). |
| 15 | Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Evidente** / **Estrutural** | Mecanismo interno do monólito (eventos síncronos do Laravel), sem rastro de escolha. Fica no HLD (Componentes). |

> Atenção ao escrever as justificativas: diga **qual E falha e por quê, com base na fonte**.
> Não escreva opinião sobre a qualidade da decisão.
