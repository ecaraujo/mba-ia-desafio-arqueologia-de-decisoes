# HLD — Horalis (estado atual)

> **Retrato do repositório no commit `683762f`** (último commit do repositório base, novembro de 2026). Cada afirmação foi conferida no código desse commit, salvo quando o texto diz que vem de um rastro.
> Os diagramas C4 correspondentes estão em [`docs/c4/`](c4/); as decisões que explicam as escolhas, em [`docs/adrs/`](adrs/README.md).
> O `docs/ARQUITETURA.md` descreve o sistema de 2019 e **está desatualizado** (schema por clínica, VPS, e-mail síncrono, disco local). Não o use como referência do estado atual.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento de consultas, com três frentes:
- **Painel web** para a equipe da clínica: agenda do dia, marcação, mudança de status, pacientes, profissionais, anexos e lista de espera.
- **API REST** para o app do paciente: login, horários livres, listar, marcar, reagendar e cancelar agendamentos.
- **Lembretes automáticos** de consulta, com 24 horas de antecedência, por WhatsApp ou SMS.

Os objetivos técnicos que o código persegue são:
- isolar os dados de cada clínica dentro de um banco compartilhado;
- proteger dados sensíveis de saúde (LGPD);
- manter a API compatível com versões antigas do app;
- enviar lembretes de forma assíncrona, sem duplicidade;
- deixar a aplicação sem estado local, para rodar com várias instâncias.

## 2. Arquitetura geral

Um **monólito Laravel 10 / PHP 8.2** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) atende o painel (Blade) e a API ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)). O mesmo código roda em três processos: PHP-FPM, agendador e worker de filas. Em volta dele ficam:
- PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md)), com schema único e `tenant_id` ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md));
- Redis, para fila ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)), cache e sessões ([ADR-013](adrs/ADR-013-sessoes-no-redis.md));
- S3, para anexos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)).

```
navegador (equipe) ──HTTPS──▶ nginx ──FastCGI──▶ app (PHP-FPM, Laravel) ──SQL──▶ PostgreSQL 16
app do paciente ───HTTPS/JSON──▶ nginx               │   └──RESP──▶ Redis 7.2 (sessão, cache)
                                                     └──HTTPS──▶ S3 (anexos) ◀──URL pré-assinada── navegador
scheduler (schedule:work) ──▶ lembretes:enfileirar ──RESP──▶ Redis (fila notificacoes)
worker (queue:work redis) ──▶ EnviarLembreteAgendamento ──HTTPS──▶ WhatsApp Cloud API │ Twilio (SMS)
app / worker ──HTTPS──▶ Sentry
```

### Ambientes

| | Desenvolvimento (verificável: `docker-compose.yml`) | Produção (segundo os rastros, **não verificável no repositório**) |
|---|---|---|
| Web/aplicação | `nginx` 1.27 + `app` (PHP 8.2-FPM) | Duas instâncias da aplicação atrás de um balanceador de carga (`docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md`, 2021-08-18) |
| Banco | `postgres` 16.15 | Amazon RDS, uma instância ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)) |
| Redis | `redis` 7.2 | Amazon ElastiCache ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)) |
| Arquivos | `s3` (`adobe/s3mock`), bucket `horalis-anexos` | Amazon S3 com bloqueio de acesso público e criptografia ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Processos de fundo | `worker` e `scheduler`, mesma imagem da aplicação | Contêiner de worker; scheduler em contêiner próprio (`d93c79b`) |
| Mensageria externa | canais com driver `log` (`.env.example`) | WhatsApp Cloud API e Twilio |

Em produção, o deploy é feito por pipeline: atualiza o código, roda as migrations e reinicia o worker. Essa descrição vem do postmortem de 2022; o repositório não contém a pipeline.

## 3. Componentes

Containers (detalhe em [`horalis-c2.puml`](c4/horalis-c2.puml)):

| Container | Tecnologia | Responsabilidade |
|-----------|-----------|------------------|
| `nginx` | nginx 1.27 | Proxy para o PHP-FPM (`app:9000`), arquivos estáticos de `public/`, gzip, bloqueio de arquivos ocultos, upload até 20 MB (`docker/nginx/default.conf`) |
| `app` | PHP 8.2-FPM, Laravel 10 | Painel, API `/api/v1`, `/health`. Na subida, aguarda o Postgres e roda `migrate` e `db:seed` (`docker/entrypoint.sh`) |
| `scheduler` | `php artisan schedule:work` | Executa `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping` (`app/Console/Kernel.php`) |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Executa os jobs de lembrete |
| `postgres` | PostgreSQL 16 | Dados de todas as clínicas no schema `public` |
| `redis` | Redis 7.2 | Fila, cache (`CACHE_DRIVER=redis`) e sessão (`SESSION_DRIVER=redis`) |
| `s3` | S3 (mock em dev) | Anexos dos agendamentos |

Componentes da aplicação (detalhe em [`horalis-c3.puml`](c4/horalis-c3.puml)):

| Componente | Onde | Papel |
|------------|------|-------|
| Controllers do painel | `app/Http/Controllers/*Controller.php`, `resources/views/` | Telas Blade da agenda, agendamentos, pacientes, profissionais, lista de espera, anexos e login |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Endpoints JSON do app ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)) |
| Autenticação | guard de sessão; Laravel Sanctum (`config/sanctum.php`) | Equipe por sessão; paciente por token opaco por dispositivo ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)) |
| Identificação de tenant | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/TenantContext.php` | Define a clínica a partir do `tenant_id` do usuário ou do paciente dono do token ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)) |
| Escopo de tenant | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` | Escopo global por `tenant_id` e preenchimento automático na criação |
| Criptografia de campos | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; `app/Criptografia/HashCpf.php` | Dados sensíveis criptografados e busca por hash HMAC do CPF ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)) |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | Horários livres, conflito e dia bloqueado; usado pelo painel e pela API |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | Upload para `tenants/{tenant}/agendamentos/{id}/{uuid}.{ext}` e URL temporária de 10 minutos ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php` | Seleção, trava e envio assíncrono ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)) |
| Canais de lembrete | `app/Lembretes/` | Interface `CanalLembrete` ([ADR-007](adrs/ADR-007-interface-de-canal-para-lembretes.md)); WhatsApp com fallback para SMS ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md), [ADR-008](adrs/ADR-008-sms-via-twilio-para-lembretes.md)); `LogCanal` quando o driver é `log` |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Ao mudar o status: log da mudança e, se cancelado, marca `avisado_em` nas entradas compatíveis da lista de espera |
| Comandos administrativos | `relatorios:faltas`, `pacientes:criptografar` | Relatório de faltas por profissional; conversão de dados legados para o formato criptografado |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. O navegador envia a requisição ao `nginx`, que repassa por FastCGI ao PHP-FPM.
2. Middleware `web`: sessão (lida no Redis), cookies criptografados, CSRF.
3. Middleware `auth`: exige usuário logado.
4. Middleware `tenant` (`IdentificarTenant`): carrega o `Tenant` do `tenant_id` do usuário e o guarda no `TenantContext` (singleton da requisição). Sem usuário, responde 401; sem clínica, 403.
5. O controller usa os models. O `TenantScope` acrescenta `where tenant_id = ?` a toda consulta dos models da clínica, e `BelongsToTenant` preenche `tenant_id` na criação.
6. Exemplo, criação de agendamento: `AgendamentoController@store` valida as chaves estrangeiras restritas ao tenant. O fim é calculado pela duração do serviço. `Disponibilidade` verifica o bloqueio do dia e o conflito de horário. O agendamento é gravado (`notas_clinicas` criptografado).
7. Mudança de status: `Agendamento::alterarStatus` dispara `AgendamentoStatusAlterado`. O listener `RegistrarMudancaDeStatus` grava no log; `AvisarListaEspera`, no cancelamento, marca `avisado_em` nas entradas da lista de espera do mesmo dia e profissional.
8. Anexo: o upload vai para o S3. `GET /anexos/{id}` confere o acesso (o escopo de tenant restringe `Anexo::findOrFail`) e redireciona para uma URL pré-assinada válida por 10 minutos.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e nome do dispositivo. A clínica é localizada pelo slug e o paciente é buscado dentro dela; um token Sanctum é emitido (201).
2. Demais rotas: middleware `api` (limite de 60 requisições por minuto por usuário ou IP), `auth:sanctum` (token Bearer) e `tenant` (clínica do paciente dono do token).
3. `GET /api/v1/horarios` calcula os horários livres via `Disponibilidade`, no fuso da clínica, rejeitando datas passadas.
4. `POST /api/v1/agendamentos` roda em transação, com `lockForUpdate` no profissional. Se o horário foi ocupado, responde 409; se está fora da agenda, 422. Com `reagendar_de`, cria o novo agendamento e cancela o anterior.
5. `DELETE /api/v1/agendamentos/{id}` cancela (só agendamentos do próprio paciente; caso contrário, 404).

### 4.3 Lembretes (assíncrono)

1. O `scheduler` executa `lembretes:enfileirar` a cada 10 minutos, sem sobreposição.
2. Para cada clínica, o comando calcula "agora" no fuso da clínica (`Tenant::agora()`). Ele seleciona os agendamentos `agendado` ou `confirmado` sem `lembrete_enviado_em` cujo início está nas próximas 24 horas.
3. Para cada agendamento, `Cache::add("lembretes:enfileirado:{id}")` (válido por 1 hora) impede o despacho duplicado. O job `EnviarLembreteAgendamento` vai para a fila `notificacoes` no Redis.
4. O `worker` executa o job (timeout de 30 s, 3 tentativas, backoff de 30, 120 e 300 s). O job recarrega o agendamento e ignora se ele foi cancelado ou já lembrado. Depois monta a mensagem (com o link de teleconsulta, se houver) e chama o canal.
5. `CanalComFallback` tenta, em ordem, WhatsApp (só se `aceita_whatsapp`) e SMS. Cada falha é logada; se todos falharem, lança `FalhaNoEnvioDoLembrete` e o job volta para nova tentativa.
6. Em caso de sucesso, grava `lembrete_enviado_em`.

## 5. Modelo de dados

Todas as tabelas ficam no schema `public` do PostgreSQL. As tabelas da clínica têm `tenant_id` com chave estrangeira para `tenants` (`database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`).

| Tabela | Colunas principais | Observações |
|--------|--------------------|-------------|
| `tenants` | `nome`, `slug`, `timezone` | Uma linha por clínica; a coluna `schema` foi removida em 2022 |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (`admin`, `recepcao`, `profissional`) | Equipe da clínica |
| `profissionais` | `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `tenant_id`, `nome`, `duracao_minutos` | Define o fim do agendamento |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Grade semanal |
| `bloqueios` | `tenant_id`, `profissional_id`, `data`, `data_fim`, `motivo` | Férias, folgas, intervalos de dias |
| `pacientes` | `tenant_id`, `nome`, `cpf` (criptografado, `text`), `cpf_hash`, `telefone`, `email`, `data_nascimento`, `senha` (hash), `aceita_whatsapp` | E-mail único por clínica (`tenant_id`, `email`); autenticável pela API |
| `agendamentos` | `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, `notas_clinicas` (criptografado), `lembrete_enviado_em`, `link_teleconsulta`, `convenio` | Status: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado` |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho`, `nome_original`, `tipo`, `tamanho` | O arquivo fica no S3; a tabela guarda a chave |
| `lista_espera` | `tenant_id`, `paciente_id`, `profissional_id` (opcional), `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (polimórfico), `name`, `token`, `abilities`, `last_used_at`, `expires_at` | Tokens Sanctum dos pacientes |
| `failed_jobs` | `uuid`, `connection`, `queue`, `payload`, `exception` | Jobs que esgotaram as tentativas |
| `password_resets` | `email`, `token` | Padrão do Laravel |

Relações: `tenants` 1–N com todas as tabelas da clínica; `profissionais` 1–N `disponibilidades`, `bloqueios` e `agendamentos`; `pacientes` 1–N `agendamentos`; `agendamentos` 1–N `anexos`.

## 6. Interfaces públicas

| Interface | Consumidor | Contrato |
|-----------|-----------|----------|
| Painel web (`routes/web.php`) | Equipe da clínica, via navegador | HTML/Blade, sessão + CSRF. Rotas: `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera` |
| API REST `/api/v1` (`routes/api.php`) | App do paciente | JSON; `POST /auth/token`; com token Bearer: `GET /horarios`, `GET /agendamentos` (paginado, 20 por página), `POST /agendamentos`, `DELETE /agendamentos/{id}`. Versão na URL; a v1 não pode quebrar contrato ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)) |
| `GET /health` | Balanceador de carga / monitoramento | `{"status":"ok"}` |
| Comandos Artisan | Operação | `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar` |
| Saída: WhatsApp Cloud API | — | `POST https://graph.facebook.com/{versão}/{phone_number_id}/messages` com template (`WHATSAPP_TEMPLATE`) |
| Saída: Twilio | — | `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` |
| Saída: S3 | — | API S3 (put, URL pré-assinada) no bucket `AWS_BUCKET` |

## 7. Escalabilidade

- **Aplicação horizontal:** a aplicação não guarda estado local. A sessão e o cache estão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e os anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)), o que permite várias instâncias atrás de um balanceador. Os rastros registram duas instâncias em produção. `TrustProxies` está configurado para rodar atrás do balanceador.
- **Trabalho assíncrono:** o envio de lembretes fica fora do ciclo de requisição, em fila Redis com worker separado ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado.md)); dá para escalar o worker de forma independente.
- **Migrations:** com schema único ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)), uma migration roda uma vez, sem custo proporcional ao número de clínicas.
- **Banco:** uma instância de Postgres para todas as clínicas; as consultas da clínica usam o índice em `tenant_id`.
- **Escala conhecida (rastros):** 900 clínicas ativas em 2025-02-03 (`contexto/slack/geral.md`); a maior clínica tinha cerca de 30 mil pacientes em 2023 (`contexto/slack/geral.md`, 2023-06-06).
- O agendador percorre todas as clínicas em sequência a cada 10 minutos, com uma consulta por clínica.

## 8. Segurança

- **Isolamento entre clínicas:** `tenant_id` com escopo global nos models e identificação da clínica pelo usuário ou dono do token, nunca por parâmetro do cliente ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md)). Há testes de isolamento em `tests/Feature/Tenancy/`. Validações de chaves estrangeiras no painel são restritas ao tenant.
- **Dados sensíveis:** CPF e notas clínicas criptografados pela aplicação (cast `encrypted`, chave `APP_KEY`). A busca por CPF usa HMAC-SHA256 com `CPF_HASH_KEY` ([ADR-014](adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas.md)). O CPF e o hash ficam ocultos na serialização do model.
- **Autenticação:** equipe por sessão; pacientes por token Sanctum opaco por dispositivo, revogável ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). Senhas com hash (`password`, cast `hashed`).
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos gerada após login e escopo de tenant ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Upload limitado a `pdf, jpg, jpeg, png, txt` e 10 MB.
- **Transporte e borda:** CSRF no painel, limite de 60 requisições por minuto na API, CORS restrito a `api/*`. O nginx nega arquivos ocultos.
- **Produção (rastros):** o RDS tem criptografia em repouso e o bucket tem criptografia e bloqueio de acesso público (`contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md`, 2021-08-10).

## 9. Observabilidade

- **Erros:** Sentry via `sentry/sentry-laravel` 4 (`config/sentry.php`, `app/Exceptions/Handler.php`), com DSN em `SENTRY_LARAVEL_DSN`. O tracing é desligado por padrão (`SENTRY_TRACES_SAMPLE_RATE=0`). O postmortem de 2022 registra que o Sentry detectou o incidente em dois minutos.
- **Logs:** canal `stderr` no `.env.example` (`LOG_CHANNEL=stderr`), coletado pelo runtime de contêineres. São logados:
  - mudanças de status de agendamento (`RegistrarMudancaDeStatus`);
  - avisos à lista de espera;
  - falhas por canal de lembrete (`CanalComFallback`);
  - lembretes em modo `log`.
- **Filas:** jobs que esgotam as tentativas vão para `failed_jobs`. O comando `lembretes:enfileirar` informa quantos lembretes enfileirou.
- **Saúde:** `GET /health`; o contêiner `app` só é dado como pronto depois de migrate e seed (`/tmp/horalis-pronto`).
- **Não encontrado no repositório:** métricas de aplicação, tracing distribuído ativo e alertas. O alerta do Sentry citado no postmortem de 2022 é configuração externa, não verificável aqui.

## 10. Riscos

Riscos identificados nesta reconstrução, a partir do código no HEAD e dos rastros. Não são decisões registradas.

| # | Risco | Evidência |
|---|-------|-----------|
| R1 | **Vazamento entre clínicas por consulta fora do escopo global.** `DB::table`, SQL cru ou `withoutGlobalScopes` não recebem o filtro de `tenant_id`; o `TenantScope` também não filtra quando não há tenant no contexto (comandos, jobs, rotas sem o middleware `tenant`). Hoje os pontos sem contexto filtram `tenant_id` explicitamente (`EnfileirarLembretes`, `RelatorioFaltas`), mas a garantia depende de disciplina e testes. | `app/Tenancy/TenantScope.php`; `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table`; ata 2022-05-20 ("Riscos discutidos") |
| R2 | `tenant_id` é **nulo permitido** nas tabelas da clínica; uma linha sem tenant não é vista por nenhuma clínica nem bloqueada pelo banco. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` (`nullable()`) |
| R3 | **Papéis não aplicados:** `users.papel` existe, mas nenhuma rota ou controller restringe ações por papel; o papel só aparece no layout. | `app/Models/User.php`, `routes/web.php`, `resources/views/layouts/painel.blade.php` |
| R4 | **Tokens da API sem expiração** (`'expiration' => null`); a revogação depende de ação manual. | `config/sanctum.php` |
| R5 | **URL de anexo transferível:** durante os 10 minutos de validade, qualquer pessoa com o link baixa o arquivo, sem login. | `app/Anexos/ArmazenamentoAnexos.php` |
| R6 | **Lista de espera não notifica o paciente:** o listener só marca `avisado_em` e grava log; não há envio de mensagem. Quem lê o nome da classe ou da coluna pode supor o contrário. | `app/Listeners/AvisarListaEspera.php` |
| R7 | **Dependência de dois provedores externos** para lembretes e de um template aprovado na Meta; instabilidade do provedor já gerou jobs presos e SMS repetidos (2024). | `app/Lembretes/`; `contexto/slack/arquitetura.md` (2024-03-12) |
| R8 | **Envio pode repetir:** se o canal envia e o job falha antes de gravar `lembrete_enviado_em`, a nova tentativa reenvia. A trava no cache cobre o enfileiramento, não o envio. | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php` |
| R9 | **Redis como ponto único** para fila, cache e sessão: a queda dele afeta o login no painel e os lembretes ao mesmo tempo. | `.env.example` (`QUEUE_CONNECTION`, `CACHE_DRIVER`, `SESSION_DRIVER` = `redis`) |
| R10 | **Gestão de chaves:** `APP_KEY` e `CPF_HASH_KEY` protegem dados sensíveis. Trocar a `CPF_HASH_KEY` invalida todos os `cpf_hash`, e perder a `APP_KEY` torna CPF e notas ilegíveis. Os valores no `.env.example` são de desenvolvimento. | `.env.example`, `app/Criptografia/HashCpf.php` |
| R11 | **Comando de conversão legado** (`pacientes:criptografar`) ainda presente. Ele opera sobre todas as clínicas via `DB::table`, sem escopo de tenant; pula valores que já decriptam (`Crypt::decryptString`). É código de manutenção de 2022 que continua executável em produção. | `app/Console/Commands/CriptografarDadosPacientes.php` |
| R12 | **Documentação desatualizada como fonte de erro:** `docs/ARQUITETURA.md` descreve mecanismos removidos (schema por clínica, `tenants:migrate`, e-mail via SMTP, disco local, VPS); agentes de IA e pessoas novas podem tratá-lo como vigente. | `docs/ARQUITETURA.md` |
| R13 | **Lacunas de conhecimento:** motivos da escolha do Postgres, da VPS e da ida para a AWS não estão em nenhuma fonte. | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md), [ADR-004](adrs/ADR-004-hospedagem-em-vps-unica.md), [ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md) |
| R14 | **Infraestrutura de produção fora do repositório:** pipeline, balanceador, RDS, ElastiCache e S3 só aparecem em rastros de 2021 e 2022; não há infraestrutura como código para confirmar o estado atual. | `docs/postmortems/2022-04-12-deploy-travado.md`; ausência de IaC no repositório |

## Fontes e limites deste documento

- **Código no commit `683762f`:** `docker-compose.yml`, `docker/`, `app/`, `config/`, `routes/`, `database/migrations/`, `.env.example`, `composer.json`.
- **Rastros, usados só para produção e contexto:** `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/*.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- **Fora do escopo:** o funcionamento interno do app mobile, que aparece só como cliente da API.
