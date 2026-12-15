# Mapa de decisões (plano das 16 ADRs)

> Rascunho de investigação montado com IA a partir das fontes. **Não é fonte.**
> Antes de escrever cada ADR, reconfira hashes (`git cat-file -e`), datas
> (`git log -1 --format=%ad --date=short <hash>`), caminhos e as citações nos rastros.

## Visão geral

| Nº | Arquivo | Data | Status | Relações | Needs Input | Divergência |
|----|---------|------|--------|----------|-------------|-------------|
| 001 | `ADR-001-monolito-laravel-com-blade.md` | 2019-04-02 | Accepted | — | — | — |
| 002 | `ADR-002-postgresql-como-banco-de-dados.md` | 2019-04-02 | Accepted | — | **sim** (porquê, alternativas) | — |
| 003 | `ADR-003-isolamento-por-schema-por-clinica.md` | 2019-04-02 | **Superseded** | superseded by 015 | — | — |
| 004 | `ADR-004-hospedagem-em-vps-unica.md` | 2019-04-02 | **Superseded** | superseded by 011 | **sim** (porquê, alternativas) | — |
| 005 | `ADR-005-lembretes-sincronos-por-comando-agendado.md` | 2019-06-04 | **Superseded** | superseded by 006 | parcial (alternativas) | — |
| 006 | `ADR-006-fila-redis-com-worker-dedicado.md` | 2020-02-12 | Accepted | supersedes 005 | — | — |
| 007 | `ADR-007-interface-de-canal-para-lembretes.md` | 2020-03-10 | Accepted | — | — | — |
| 008 | `ADR-008-sms-via-twilio-para-lembretes.md` | 2020-03-10 | Accepted | depends on 007; amended by 016 | parcial (outros provedores) | — |
| 009 | `ADR-009-api-rest-versionada-na-url.md` | 2021-02-17 | Accepted | depends on 001 | parcial (GraphQL de 2019) | — |
| 010 | `ADR-010-autenticacao-da-api-com-sanctum.md` | 2021-02-17 | Accepted | relates to 009 | — | — |
| 011 | `ADR-011-migracao-da-infraestrutura-para-aws.md` | 2021-06-07 | Accepted | supersedes 004 | **sim** (porquê, alternativas, data exata) | — |
| 012 | `ADR-012-anexos-no-s3-com-url-pre-assinada.md` | 2021-08-10 | Accepted | depends on 011 | parcial (alternativas) | — |
| 013 | `ADR-013-sessoes-no-redis.md` | 2021-08-10 | Accepted | depends on 006; relates to 012 | parcial (alternativas) | — |
| 014 | `ADR-014-criptografia-de-cpf-e-notas-clinicas.md` | 2022-05-04 | Accepted | — | — | — |
| 015 | `ADR-015-schema-unico-com-tenant-id.md` | 2022-05-20 | Accepted | supersedes 003; depends on 014 | — | **sim** (deploy × economia) |
| 016 | `ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md` | 2023-09-12 | Accepted | amends 008; depends on 007 | — | — |

Decisões do mesmo dia podem vir em qualquer ordem; a numeração segue a data.

**Pares que precisam aparecer nas duas pontas** (critério de aceite):
003 ⇄ 015 (supersedes / superseded by), 004 ⇄ 011, 005 ⇄ 006, 008 ⇄ 016 (amends / amended by).
Para `depends on` e `relates to`, declare em uma ponta (a dependente) e, se declarar
nas duas, mantenha **uma seta só** por par no Mermaid.

**Arestas do Mermaid (exatamente estas 12, uma por par):**

```
015 -- supersedes --> 003
011 -- supersedes --> 004
006 -- supersedes --> 005
016 -- amends --> 008
008 -- depends on --> 007
016 -- depends on --> 007
009 -- depends on --> 001
010 -- relates to --> 009
012 -- depends on --> 011
013 -- depends on --> 006
013 -- relates to --> 012
015 -- depends on --> 014
```

Regra prática: `depends on` / `relates to` são declarados **só na ADR de origem da seta**
(ex.: a 015 declara `depends on` 014; a 014 não declara nada sobre a 015). Por isso a
tabela acima **não** traz `relates to 015` na ADR-014: deixe a coluna de relações dela vazia.
Substituição e emenda, ao contrário, são declaradas nas duas pontas, mas desenhadas com
uma seta só.

---

## ADR-001 — Monólito Laravel com telas em Blade

- **Data:** 2019-04-02 (ata do kickoff). Commits do mesmo período: `c5c258b` e `92b00f0` (2019-04-01).
- **Status:** Accepted (o HEAD continua monólito Laravel 10 com Blade).
- **Contexto (ata 2019-04-02, §2):** MVP em 3 meses para 3 clínicas; time de 2 pessoas que domina PHP/Laravel; telas são formulários e listagens.
- **Opções:** (1) monólito PHP/Laravel + Blade — escolhida; (2) back-end Node + SPA React — descartada (sem experiência do time, prazo).
- **Consequências (das fontes):** + entrega no prazo (MVP no ar em 2019-07-01, Slack #arquitetura); + um projeto só. − Rafael anota que "pode fazer sentido rever no futuro se houver app ou front mais rico" (ata); quando veio o app, a API foi feita **dentro** do monólito (ADR-009).
- **Observação para a ADR:** `docs/ARQUITETURA.md` cita "separar a agenda num microsserviço em 2020"; isso nunca aconteceu e não há registro de decisão — mencionar só como intenção não executada, sem opinar.
- **Evidências:** `c5c258b` (projeto inicial laravel 5.8), `92b00f0` (remove frontend do skeleton: apaga `webpack.mix.js`, `package.json`, Vue), `contexto/atas/2019-04-02-kickoff-tecnico.md`, `docs/ARQUITETURA.md`, `resources/views/layouts/painel.blade.php`, `composer.json`.

## ADR-002 — PostgreSQL como banco de dados

- **Data:** 2019-04-02 (ata). `c5c258b` já traz `DB_CONNECTION=pgsql` no `.env.example`.
- **Status:** Accepted (HEAD: `postgres:16.15-alpine` no `docker-compose.yml`).
- **Contexto:** a ata só diz "Banco: Postgres (o Rafael já deixou configurado)".
- **Needs Input:** por que Postgres; quais alternativas foram consideradas (MySQL é o padrão mais comum em Laravel, mas **não escreva isso como alternativa considerada** — só como pergunta, se quiser).
- **Consequências observáveis (sem inventar motivo):** a decisão seguinte (schema por clínica, ADR-003) depende de `search_path`, recurso de schemas do Postgres — `7a4da6a`. Upgrades de versão ao longo do tempo (`ea99585` 13, `3962b4f` 15, `c83bd4a` 16).
- **Evidências:** `c5c258b`, `.env.example`, `config/database.php`, `docker-compose.yml`, ata 2019-04-02.

## ADR-003 — Isolamento de clínicas por schema (um schema por clínica)

- **Data:** 2019-04-02 (ata, §3). Implementação: `3b304c1` (2019-05-06 wip tenancy), `7a4da6a` (2019-05-08), `797ec44` (2019-05-10 `tenants:migrate`), `47031f4` (2019-05-17 `tenants:criar`).
- **Status:** Superseded — **superseded by ADR-015**.
- **Contexto:** dados de saúde (sensíveis pela LGPD); advogado recomenda isolamento "da forma mais forte que for viável".
- **Opções:** (1) schema por clínica `clinica_<slug>` com `search_path` — escolhida; (2) banco único com coluna `clinica_id` — descartada por risco de vazamento ("basta uma consulta sem o filtro").
- **Consequências:** + uma consulta esquecida não enxerga outra clínica (ata, ARQUITETURA.md). − exige comando para migrar todos os schemas e criar schema de clínica nova (ata); − tempo de migration cresce com o nº de clínicas: incidente de 2022-04-12, 5h30 para 380 schemas (postmortem).
- **Evidências:** `7a4da6a`, `797ec44`, `47031f4`, `app/Http/Middleware/DefinirSchemaTenant.php` (existe no histórico), `app/Tenancy/GerenciadorSchemas.php` (histórico), `docs/ARQUITETURA.md`, ata 2019-04-02, `docs/postmortems/2022-04-12-deploy-travado.md`. Remoção: `827b1b7`.

## ADR-004 — Hospedagem em uma VPS única

- **Data:** 2019-04-02 (ata, §2: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups"). Script: `48fa4b5` (2019-06-25 `scripts/deploy.sh`, `scripts/crontab`).
- **Status:** Superseded — **superseded by ADR-011**.
- **Needs Input:** por que VPS; alternativas avaliadas.
- **Consequências (das fontes):** − Postgres "apertado na VPS de tarde" (Slack 2020-02-12); − SMTP da VPS lento (Slack 2020-02-11); − disco a 85% por dumps de backup (Slack 2020-05-06); − SQS descartado porque "a gente nem tá na aws" (Slack 2020-02-12).
- **Evidências:** `48fa4b5`, `scripts/deploy.sh` (histórico), `docs/ARQUITETURA.md` §Infraestrutura, ata 2019-04-02. Remoção: `cad4e26`.

## ADR-005 — Lembretes enviados de forma síncrona por comando agendado

- **Data:** 2019-06-04 (`2187466` "lembrete de consulta por email"). Slack de 2019-06-03 confirma. A ata de 2019-04-02 já previa "comando agendado no cron".
- **Status:** Superseded — **superseded by ADR-006**.
- **Contexto:** lembrete por e-mail estava no escopo do MVP (ata §1).
- **Decisão:** comando `lembretes:enviar` a cada 10 min via `schedule:run` no cron, envio síncrono por SMTP. "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, Slack 2019-06-03).
- **Needs Input:** alternativas consideradas em 2019 (o "por enquanto" sugere que fila foi cogitada, mas não há registro — não afirme).
- **Consequências:** − em 2020-02 o comando levava 14 min, sobrepunha execuções e duplicava lembretes (Slack 2020-02-11).
- **Evidências:** `2187466`, `app/Console/Commands/EnviarLembretes.php` (histórico), `app/Console/Kernel.php`, `docs/ARQUITETURA.md` §Lembretes, Slack #arquitetura 2019-06-03.

## ADR-006 — Fila no Redis com worker dedicado para lembretes

- **Data:** 2020-02-12 (Slack, decisão "fechado: redis + worker dedicado"; commit `e4cf1d5` no mesmo dia).
- **Status:** Accepted — **supersedes ADR-005**.
- **Contexto:** duplicação de lembretes por sobreposição; SMTP lento (Slack 2020-02-11).
- **Opções:** (1) só `withoutOverlapping` — insuficiente, atrasa lembretes (Juliana); (2) fila driver `database` — descartada: polling/lock pesaria no Postgres e dúvida de schema (Rafael); (3) SQS — descartada: não estavam na AWS; (4) **Redis + worker dedicado** — escolhida.
- **Decisão:** `lembretes:enviar` vira `lembretes:enfileirar`; job `EnviarLembreteAgendamento` na fila `notificacoes`; `withoutOverlapping` junto; trava por agendamento no cache.
- **Consequências:** + enfileirar roda em 3 s, sem duplicados (Slack 2020-02-17/18); + jobs puderam ser reprocessados no incidente de 2022 (postmortem). − mais um componente para operar (Redis, worker); − ajuste fino de timeout/tries em 2024 (`83763e2`, Slack 2024-03-12).
- **Evidências:** `e4cf1d5`, `2fb26b9`, `d79772d`, `6252025`, `8142e75`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `docker-compose.yml`, Slack #arquitetura 2020-02-11/12.

## ADR-007 — Interface `CanalLembrete` para os canais de lembrete

- **Data:** 2020-03-10 (Slack + commit `850b301` no mesmo dia).
- **Status:** Accepted (interface existe no HEAD: `app/Lembretes/CanalLembrete.php`).
- **Contexto:** pedido de SMS e, no futuro, WhatsApp ("um dia vai ter WhatsApp, deixa preparado", Helena).
- **Decisão:** o job não chama o provedor direto; `CanalLembrete::enviar($paciente, $mensagem)`; e-mail vira uma implementação; canal único configurado no `.env` ("por enquanto simples").
- **Opções:** só a escolhida aparece na fonte além de "chamar o Twilio direto" implícito → registre o que há; marque `Needs Input` para outras alternativas se quiser listar.
- **Consequências:** + WhatsApp entrou em 2023 "quase sem mexer no job"; "a interface de 2020 se pagou" (Slack #geral 2023-09-12).
- **Evidências:** `850b301`, `16d93d2` (fallback/fábrica), `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, Slack #arquitetura 2020-03-10.

## ADR-008 — SMS via Twilio como canal de lembrete

- **Data:** 2020-03-10 (Slack: "vamos de SMS… olhei o Twilio"). Commits `8aad430` (2020-03-12), `ecca671` (2020-03-16).
- **Status:** Accepted — **depends on ADR-007**; **amended by ADR-016** (SMS deixa de ser canal único e vira fallback).
- **Contexto:** faltas a 22% (Odonto Vila Mariana); "paciente não lê e-mail".
- **Opções:** (1) continuar só no e-mail com outro texto/horário (Marcos) — descartada; (2) WhatsApp — "bem burocrático" hoje (Juliana); (3) **SMS via provedor externo (Twilio)** — escolhida ("API simples e tem número brasileiro").
- **Needs Input:** outros provedores de SMS avaliados.
- **Consequências:** − custo por mensagem (Slack 2020-03-11; 2023-09-12 "caro por mensagem"); − instabilidade do provedor em 2024-03-11 gerou jobs presos/repetidos (Slack 2024-03-12).
- **Evidências:** `8aad430`, `ecca671`, `13eb367`, `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, Slack #arquitetura 2020-03-10.

## ADR-009 — API REST versionada na URL (`/api/v1`) dentro do monólito

- **Data:** 2021-02-17 (Slack). Implementação `4381c6b` (2021-03-02) … `4f09b9c` (2021-03-23); em produção 2021-03-24.
- **Status:** Accepted — **depends on ADR-001**.
- **Contexto:** app do paciente (escopo: horários livres, marcar, listar, cancelar); app de loja não força atualização.
- **Opções:** (1) **REST com versão na URL** — escolhida (fácil de ver no log, rotear, base URL no app); (2) versão no header (Marcos) — descartada. API mora no mesmo monólito (`routes/api.php`).
- **Needs Input:** `docs/ARQUITETURA.md` (2019) planejava "API GraphQL"; nenhuma fonte diz por que GraphQL não foi adotado nem se foi considerado em 2021.
- **Consequências:** + app 3.0 continua em `/api/v1`, sem v2 (Slack 2023-08-01). − compromisso de não quebrar contrato (v1 viva enquanto houver app antigo).
- **Evidências:** `4381c6b`, `c1f87bc`, `5d1b376`, `b267361`, `routes/api.php`, `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`, Slack #arquitetura 2021-02-17.

## ADR-010 — Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

- **Data:** 2021-02-17 (Slack: "fechado: REST, /api/v1, Sanctum com um token por dispositivo"). Commits `4381c6b` (2021-03-02), `e75f608` (2021-03-04).
- **Status:** Accepted — **relates to ADR-009**.
- **Opções:** (1) JWT com `tymon/jwt-auth` (Beatriz) — descartada: difícil revogar (celular perdido, paciente bloqueado), blacklist/refresh "reinventa sessão"; (2) **Sanctum** — escolhida: token opaco no banco, revogar é apagar a linha; oficial do Laravel.
- **Nota de evolução (não é outra ADR):** em 2021 o tenant vinha pelo header `X-Clinica` (Slack 2021-02-18); desde `9356b12` (2022-07-12) o tenant é o do dono do token. Pode ser citado na ADR-015.
- **Evidências:** `4381c6b`, `e75f608`, `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, Slack 2021-02-17.

## ADR-011 — Migração da infraestrutura para a AWS

- **Data:** 2021-06-07 (Slack: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá"). Commits relacionados: `69b2887` (2021-05-11 load balancer / `TrustProxies`), `cad4e26` (2021-06-08 remove deploy da VPS), `d93c79b` (2021-06-15 scheduler em contêiner próprio).
- **Status:** Accepted — **supersedes ADR-004**.
- **Needs Input:** **por que** migrar; **alternativas**; **quando** foi decidido (a fonte só tem o anúncio de conclusão — exemplo literal do aviso do `contexto/LEIA-ME.md`). Não use o comentário de 2020 ("se um dia a gente for pra lá a gente revê") como motivo.
- **Consequências (das fontes):** + permitiu duas instâncias atrás de balanceador (Slack 2021-08-10) — o que expôs estado local (ADR-012, ADR-013); + criptografia em repouso do RDS (e-mail DPO); − limite de conexões do RDS vira preocupação (ata 2022-05-20).
- **Evidências:** `69b2887`, `cad4e26`, `d93c79b`, `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, Slack #arquitetura 2021-06-07, postmortem 2022 §Contexto da infraestrutura.

## ADR-012 — Anexos no S3 com download por URL pré-assinada

- **Data:** 2021-08-10 (Slack + commit `72295a3`).
- **Status:** Accepted — **depends on ADR-011**.
- **Contexto:** com a 2ª instância, upload numa e download na outra → 404 (disco local).
- **Decisão:** S3, bucket com bloqueio de acesso público e criptografia, role só put/get; `temporaryUrl` expirando em minutos; comando de migração dos 41 mil arquivos.
- **Needs Input:** alternativas consideradas (nenhuma aparece; a decisão foi tomada em ~25 min no Slack).
- **Consequências:** + app sem estado local de arquivos, duas instâncias de volta (Slack 2021-08-18). − dependência do S3; em dev, serviço S3 local no compose.
- **Evidências:** `72295a3`, `1eec607`, `220dd2e`, `6ac7756`, `app/Anexos/ArmazenamentoAnexos.php` (`VALIDADE_MINUTOS = 10`), `config/filesystems.php`, `docker-compose.yml` (serviço `s3`), Slack 2021-08-10.

## ADR-013 — Sessões no Redis

- **Data:** 2021-08-10 (Slack: "no mesmo movimento a sessão vai pro Redis"). Commit `4e96d46` (2021-08-17).
- **Status:** Accepted — **depends on ADR-006** (Redis já existia: "usa a conexão que já existe"); **relates to ADR-012**.
- **Needs Input:** alternativas (ex.: sessão no banco, sticky session) — não aparecem.
- **Evidências:** `4e96d46`, `config/session.php`, `.env.example` (`SESSION_DRIVER=redis`), Slack 2021-08-10, `docs/ARQUITETURA.md` (sessão em arquivo, estado anterior).

## ADR-014 — Criptografia em nível de campo de CPF e notas clínicas, com hash para busca

- **Data:** 2022-05-04 (resposta do Rafael aceitando, na thread `contexto/emails/2022-05-03-dpo-criptografia.md`). Se preferir alinhar ao nome do arquivo, 2022-05-03 (recomendação da DPO). Commits `1be1d22` (2022-05-10), `98ff77d` (2022-05-12), `1896d92` (2022-05-17).
- **Status:** Accepted.
- **Contexto:** avaliação de unificar dados das clínicas; DPO.
- **Opções:** (1) apenas criptografia em repouso do RDS — descartada pela DPO (não protege contra acesso pela aplicação/consulta); (2) **cast `encrypted` em `cpf` e `notas_clinicas` + `cpf_hash` HMAC-SHA256 com chave própria** — escolhida.
- **Consequências:** + condição para a unificação (ata 2022-05-20); + busca por CPF preservada. − CPF não pesquisável diretamente, só por hash exato; − chave `CPF_HASH_KEY` separada do banco a gerenciar.
- **Evidências:** `1be1d22`, `98ff77d`, `1896d92`, `0b019de`, `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, e-mail 2022-05-03/04, ata 2022-05-20.

## ADR-015 — Schema único com `tenant_id` e escopo global na aplicação

- **Data:** 2022-05-20 (ata). Implementação `396964c` (06-07), `e75b0d0` (06-08), `08fab1a` (06-09), `f60eb60` (06-14), `f61f605` (06-21), `827b1b7` (06-28), `9356b12` (07-12); limpeza `d7a7363` (08-09).
- **Status:** Accepted — **supersedes ADR-003**; **depends on ADR-014**.
- **Contexto:** postmortem 2022-04-12 (5h30, 380 schemas, estado misto); previsão de >600 clínicas.
- **Opções:** (a) schemas + migrations em paralelo — descartada; (b) banco por clínica — descartada; (c) RLS do Postgres — descartada (pool de conexões, falta de domínio); (d) **`tenant_id` + trait `BelongsToTenant` + escopo global + middleware** — escolhida. Detalhes na ata.
- **Divergência (obrigatória na ADR):**
  - Ata 2022-05-20: motivo é o **deploy**; economia de RDS "não foi motivo da escolha".
  - Slack #geral 2023-10-17: Helena diz que "a unificação do banco foi pra economizar no RDS"; Thiago concorda que a conta caiu.
  - **Fonte adotada: a ata.** Justificativa: documento formal, contemporâneo, com todos os decisores, que trata explicitamente desse ponto; a mensagem de 2023 é informal, 17 meses depois, de quem não estava na reunião (Helena), e o `LEIA-ME.md` avisa que chat é "de memória". A queda de custo é registrada como **consequência** (efeito colateral previsto pelo Thiago na ata), não como motivo.
- **Consequências:** + `php artisan migrate` normal, sem estado misto; + menos conexões. − perde-se a separação física: risco de consulta fora do escopo (`DB::table`, SQL cru, `withoutGlobalScopes`), mitigado por testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`); − bug de fuso nos lembretes surgiu na reescrita do comando (Slack #geral 2022-11-08, `81c9949`).
- **Evidências:** commits acima, `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, ata 2022-05-20, postmortem, Slack #arquitetura 2022-06-27, Slack #geral 2023-10-17.

## ADR-016 — WhatsApp Cloud API como canal principal, com fallback para SMS

- **Data:** 2023-09-12 (anúncio no Slack #geral + commit `16d93d2` no mesmo dia). Antes: `174d1ba` (2023-09-05), `e1dc55f` (2023-09-06 opt-in).
- **Status:** Accepted — **amends ADR-008**; **depends on ADR-007**.
- **Contexto:** piloto em 40 clínicas (jul–ago/2023): faltas 18% → 11%.
- **Opções:** (1) manter só SMS — descartada (caro por mensagem, menos lido); (2) WhatsApp via **BSP** — descartada (cobram por cima da Meta, mais um intermediário com dado de paciente); (3) **Cloud API da Meta direto** — escolhida (template aprovado + uma chamada HTTP).
- **Decisão:** WhatsApp só para paciente com `aceita_whatsapp`; sem aceite ou em falha → SMS (`CanalComFallback`).
- **Consequências:** + redução de faltas no piloto. − depende de template aprovado na Meta; − duas integrações externas para manter.
- **Evidências:** `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f`, `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, Slack #geral 2023-09-12.
- **Nota:** a remoção do `EmailCanal` em `5b4aca3` (2023-12-05) é limpeza de código que já não era usado desde `16d93d2` (que trocou `'canal' => env(...)` por `'canais' => ['whatsapp', 'sms']`). Pode ser citada aqui como consequência; não é ADR própria (ver `03-candidatos-descartados.md`).

---

## Decisões que ficaram fora do plano por limite de 16 (reserva)

Se, ao reconferir as fontes, alguma ADR acima cair (por exemplo, se você concluir que
ADR-013 não é decisão separada da ADR-012), estes são os substitutos, ambos com `Needs Input`
forte por não terem rastro nenhum:

- **Sentry para rastreamento de erros** — `2bc64ae` (2019-09-10), `config/sentry.php`; vigente (`sentry/sentry-laravel ^4.1`, `4e03756`). Postmortem 2022 cita Sentry como "o que funcionou".
- **Eventos de domínio para mudança de status do agendamento** — `8aad4ed` (2022-10-04), `9c5c3ab`, `3f24942`; `app/Events/AgendamentoStatusAlterado.php`.

Se não forem usados, eles **devem** aparecer na lista de descartados do índice com a justificativa.
