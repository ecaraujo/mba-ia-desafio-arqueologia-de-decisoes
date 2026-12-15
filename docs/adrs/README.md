# Decisões arquiteturais da Horalis (2019–2025)

Esta pasta reúne as ADRs (Architecture Decision Records) da Horalis. Elas foram **reconstruídas** em 2026 a partir do código, do histórico do git e dos rastros que sobraram:
- as atas, o e-mail e os canais do Slack em `contexto/`;
- `docs/ARQUITETURA.md`;
- `docs/postmortems/`.

Nenhuma dessas decisões foi registrada como ADR na época.

Formato MADR, com títulos em português. Cada ADR traz status, data, relações e evidências (commits e arquivos do repositório, mais os rastros de onde saiu o porquê).

- **Status:** `Accepted` (vigente) ou `Superseded` (substituída por outra ADR, indicada nos metadados).
- **Data:** a data da decisão, sustentada por um commit ou rastro citado na própria ADR.
- **Needs Input:** marca o que as fontes não respondem (motivo, alternativas, consequências). É uma pergunta em aberto, não uma lacuna esquecida.
- Os artefatos de trabalho da reconstrução (inventário de fontes, mapa de decisões, checklist) estão em [`_trabalho/`](_trabalho/00-LEIA-PRIMEIRO.md). Eles não são ADRs.

## ADRs

| Nº | Título | Status | Data | Arquivo |
|----|--------|--------|------|---------|
| 001 | Monólito PHP/Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 | [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) |
| 003 | Isolamento das clínicas por schema (um schema por clínica) | Superseded | 2019-04-02 | [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) |
| 004 | Hospedagem em uma VPS única | Superseded | 2019-04-02 | [ADR-004](ADR-004-hospedagem-em-vps-unica.md) |
| 005 | Lembretes enviados de forma síncrona por comando agendado | Superseded | 2019-06-04 | [ADR-005](ADR-005-lembretes-sincronos-por-comando-agendado.md) |
| 006 | Fila no Redis com worker dedicado para o envio de lembretes | Accepted | 2020-02-12 | [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md) |
| 007 | Interface `CanalLembrete` para os canais de envio de lembrete | Accepted | 2020-03-10 | [ADR-007](ADR-007-interface-de-canal-para-lembretes.md) |
| 008 | SMS via Twilio como canal de lembrete | Accepted | 2020-03-10 | [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md) |
| 009 | API REST para o app do paciente, versionada na URL (`/api/v1`), dentro do monólito | Accepted | 2021-02-17 | [ADR-009](ADR-009-api-rest-versionada-na-url.md) |
| 010 | Autenticação da API com Laravel Sanctum (token opaco por dispositivo) | Accepted | 2021-02-17 | [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) |
| 011 | Migração da infraestrutura de produção da VPS para a AWS | Accepted | 2021-06-07 | [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md) |
| 012 | Anexos no Amazon S3 com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) |
| 013 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-013](ADR-013-sessoes-no-redis.md) |
| 014 | Criptografia em nível de campo de CPF e notas clínicas, com hash com chave para a busca | Accepted | 2022-05-04 | [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md) |
| 015 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-015](ADR-015-schema-unico-com-tenant-id.md) |
| 016 | WhatsApp pela Cloud API da Meta como canal principal de lembrete, com fallback para SMS | Accepted | 2023-09-12 | [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) |

ADRs com **Needs Input** relevante:
- [ADR-002](ADR-002-postgresql-como-banco-de-dados.md): motivo e alternativas;
- [ADR-004](ADR-004-hospedagem-em-vps-unica.md): motivo e alternativas;
- [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md): motivo, alternativas e data da decisão.

ADR com **divergência entre fontes** registrada: [ADR-015](ADR-015-schema-unico-com-tenant-id.md). A ata diz que o motivo foi o deploy; o Slack de 2023 diz que foi a economia no RDS. A ADR adota a ata e explica por quê.

## Linha do tempo

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel com Blade
         : ADR-002 PostgreSQL
         : ADR-003 Schema por clínica (Superseded)
         : ADR-004 VPS única (Superseded)
         : ADR-005 Lembretes síncronos no cron (Superseded)
    2020 : ADR-006 Fila Redis e worker
         : ADR-007 Interface CanalLembrete
         : ADR-008 SMS via Twilio
    2021 : ADR-009 API REST /api/v1
         : ADR-010 Sanctum
         : ADR-011 Migração para AWS
         : ADR-012 Anexos no S3
         : ADR-013 Sessões no Redis
    2022 : ADR-014 Criptografia de CPF e notas
         : ADR-015 Schema único com tenant_id
    2023 : ADR-016 WhatsApp com fallback SMS
```

Em 2024 e 2025 houve mudanças no repositório (upgrades, ajustes de fila, refatorações, ambiente de desenvolvimento), mas nenhuma passou pela regra dos 3 Es. Veja a lista de candidatos descartados abaixo.

## Relações entre as ADRs

Uma seta por par de ADRs relacionadas, no sentido em que a relação é declarada nos metadados. Nos pares de substituição e emenda, a ADR de destino declara o termo inverso (`superseded by`, `amended by`).

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR003["ADR-003<br/>Schema por clínica<br/>(Superseded)"]
    ADR004["ADR-004<br/>VPS única<br/>(Superseded)"]
    ADR005["ADR-005<br/>Lembretes síncronos<br/>(Superseded)"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Interface CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia de campos"]
    ADR015["ADR-015<br/>Schema único com tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR015 -- supersedes --> ADR003
    ADR011 -- supersedes --> ADR004
    ADR006 -- supersedes --> ADR005
    ADR016 -- amends --> ADR008
    ADR008 -- depends on --> ADR007
    ADR016 -- depends on --> ADR007
    ADR009 -- depends on --> ADR001
    ADR010 -- relates to --> ADR009
    ADR012 -- depends on --> ADR011
    ADR013 -- depends on --> ADR006
    ADR013 -- relates to --> ADR012
    ADR015 -- depends on --> ADR014
```

A [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) não tem relação declarada e por isso não aparece no grafo.

## Candidatos avaliados que não viraram ADR

Critério: a **regra dos 3 Es**. Para virar ADR, a decisão precisa ser **estrutural** (muda a forma do sistema: componentes, dados, contratos, integrações), **evidente** (dá para identificar a escolha entre alternativas e o que ela mudou) e **estável** (foi adotada para durar, não como teste, correção pontual ou ajuste fino). Cada candidato abaixo falha em pelo menos um E.

| Candidato | Evidência | E que falha | Justificativa |
|-----------|-----------|-------------|---------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; reverts `c99efbb`, `307e564`, `a9de541`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-06) | Estável | Foi um teste com prazo: "é teste. duas semanas e a gente decide" (Rafael, 2023-05-09). Foi revertido por completo depois do resultado: "não compensou" (Marcos, 2023-06-06). O sistema voltou ao estado anterior, então nada foi adotado para durar. Por isso não cabe nem como ADR `Rejected`. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | Estrutural | Ferramenta de formatação de código do time; não muda componente, dado, contrato nem integração do sistema. |
| Ajuste de `timeout`, `tries` e `backoff` do job de lembrete e do worker | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | Estrutural, Estável | Ajuste de parâmetros dentro da fila já decidida ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)), em resposta a uma instabilidade do provedor de SMS. Não há escolha de arquitetura. |
| Upgrades de framework e de versões (Laravel 6, 8, 9 e 10; PHP 7.4 a 8.2; Postgres 13, 15 e 16; Redis 7) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`, `ea99585`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` (2023-07-05) | Evidente | Manutenção de versão dentro de escolhas já registradas ([ADR-001](ADR-001-monolito-laravel-com-blade.md), [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)), sem escolha entre alternativas: "nada, só dependência" (Rafael, 2023-07-05). |
| Correção do fuso horário no enfileiramento de lembretes | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | Estrutural, Estável | Hotfix de um bug introduzido na reescrita do comando; não muda a forma do sistema. O episódio está registrado como consequência na [ADR-015](ADR-015-schema-unico-com-tenant-id.md). |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`, `16d93d2` | Evidente | Remove código que não era mais usado: desde `16d93d2` a configuração de canais só lista `whatsapp` e `sms`. A escolha de canais está nas [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md) e [ADR-016](ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md). O commit não tem rastro de discussão. |
| "Próximos passos" do documento de 2019: app em React Native com API GraphQL e agenda como microsserviço em 2020 | `fd9a487`, `dd800dc`; `docs/ARQUITETURA.md` | Evidente, Estável | Intenções escritas em 2019 que nunca foram executadas nem decididas. O código mostra o contrário: monólito e API REST. A ausência do GraphQL está marcada como Needs Input na [ADR-009](ADR-009-api-rest-versionada-na-url.md). |
| Extração do serviço de disponibilidade da agenda (`App\Agenda\Disponibilidade`) | `e3b2252`, `a09664a`, `8cd4f7d` | Estrutural | Refatoração interna do monólito, sem efeito em containers, dados ou contratos públicos. |
| Sentry para rastreamento de erros | `2bc64ae`, `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md` | Evidente | Ferramenta de observabilidade adotada num commit sem mensagem nem rastro de escolha entre alternativas. Aparece no [HLD](../HLD.md) (Observabilidade). |
| Evento `AgendamentoStatusAlterado` com listeners de log e de lista de espera | `8aad4ed`, `9c5c3ab`, `3f24942` | Estrutural, Evidente | Mecanismo interno do Laravel (eventos síncronos no mesmo processo), sem rastro de escolha entre alternativas. Aparece no [HLD](../HLD.md) (Componentes). |
| Regras de processo de deploy (sem deploy na sexta, congelamento de fim de ano, janela fora do horário comercial) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `docs/postmortems/2022-04-12-deploy-travado.md` | Estrutural | Processo do time, não arquitetura do sistema. |
| Convenção de nomes de branch (`feat/`, `fix/`) | `contexto/slack/arquitetura.md` (2021-07-14) | Estrutural, Estável | Convenção do time, seguida de forma irregular: "ninguém segue muito". |
| Ambiente de desenvolvimento: entrypoint que aguarda o Postgres e roda migrate/seed, remoção do mailhog, imagens com tag fixa | `eff7ee9`, `9ca4b39`, `989d7cc`; `contexto/slack/arquitetura.md` (2025-03-11) | Estrutural | Ergonomia do ambiente local, sem efeito na arquitetura do sistema. |
| Versionar o `composer.lock` | `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | Estrutural | Prática de build e gestão de dependências. |
| Progresso e tempo por schema no `tenants:migrate` | `6d40f5d`, `d2bbdab`; `docs/postmortems/2022-04-12-deploy-travado.md` | Estrutural, Estável | Melhoria de log de uma ferramenta que deixou de existir com a [ADR-015](ADR-015-schema-unico-com-tenant-id.md). |
