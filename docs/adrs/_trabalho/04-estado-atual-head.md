# Estado atual (HEAD) — fatos para o HLD e o C4

> Levantado no HEAD `683762f`. Cada item traz o arquivo onde foi conferido.
> Distinga sempre **o que o código prova** (ambiente do `docker-compose.yml`) do que
> **só os rastros dizem sobre produção** (AWS, balanceador, duas instâncias). No HLD,
> diga a origem de cada informação de produção e que ela não é verificável no repositório.

## Pessoas e sistemas externos (C1)

| Elemento | Tipo | Relação com a Horalis | Onde conferir |
|----------|------|------------------------|---------------|
| Equipe da clínica (papéis `admin`, `recepcao`, `profissional`) | Pessoa | usa o painel web (agenda, pacientes, anexos, lista de espera) | `app/Models/User.php`, `routes/web.php` |
| Paciente | Pessoa | usa o app; recebe lembretes por WhatsApp ou SMS | `routes/api.php`, `app/Lembretes/` |
| App do paciente (mobile, fora do repositório) | Sistema externo | consome `/api/v1` via HTTPS/JSON com token Bearer (Sanctum) | `routes/api.php`, `app/Http/Controllers/Api/V1/AuthController.php` |
| WhatsApp Cloud API (Meta) | Sistema externo | envio de lembrete (canal principal) — `https://graph.facebook.com/{versao}/{phone_number_id}/messages` | `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php` |
| Twilio (SMS) | Sistema externo | envio de lembrete (fallback) — `https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` | `app/Lembretes/Canais/SmsTwilio.php` |
| Sentry | Sistema externo | recebe erros/exceções | `config/sentry.php`, `composer.json` (`sentry/sentry-laravel ^4.1`) |
| Amazon S3 | sistema externo **ou** container de dados (escolha e justifique; recomendado: container "Armazenamento de anexos" com tecnologia "Amazon S3 (S3 compatível em dev)") | guarda anexos; download por URL pré-assinada (10 min) | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `docker-compose.yml` |

E-mail **não** é mais canal de lembrete (`MAIL_MAILER=log` no `.env.example`; `config/lembretes.php`
só tem `whatsapp` e `sms`). Não coloque servidor SMTP no C1.

## Containers (C2) — todos os que existem hoje

Do `docker-compose.yml` (todos os serviços; nenhum pode ficar de fora):

| Container | Tecnologia | Papel | Relações (com protocolo) |
|-----------|-----------|-------|---------------------------|
| `nginx` | nginx 1.27 | servidor web / proxy reverso, arquivos estáticos de `public/`, gzip | navegador → nginx: HTTP(S); nginx → app: **FastCGI** (`app:9000`) |
| `app` | PHP 8.2-FPM, Laravel 10 | painel Blade + API REST `/api/v1` + `/health`; roda `migrate` e `db:seed` na subida | app → postgres: **SQL/TCP 5432 (pdo_pgsql)**; app → redis: **RESP/TCP 6379 (predis)** para sessão, cache e enfileirar jobs; app → S3: **HTTPS, API S3**; app → Sentry: HTTPS |
| `worker` | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | executa `EnviarLembreteAgendamento` | worker → redis: RESP; worker → postgres: SQL; worker → WhatsApp Cloud API: **HTTPS/JSON (Graph API)**; worker → Twilio: **HTTPS (REST, form)** |
| `scheduler` | mesma imagem, `php artisan schedule:work` | dispara `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`) | scheduler → postgres: SQL; scheduler → redis: RESP (trava `Cache::add` e despacho) |
| `postgres` | PostgreSQL 16 | banco único, schema `public`, linhas com `tenant_id` | — |
| `redis` | Redis 7.2 | fila (`notificacoes`, `default`), cache, sessões | — |
| `s3` | `adobe/s3mock` (dev) / Amazon S3 (produção, segundo os rastros) | bucket `horalis-anexos` | navegador → S3: HTTPS (URL pré-assinada) |

Produção, segundo os rastros (não verificável no código): AWS com RDS (Postgres), ElastiCache (Redis),
S3, balanceador de carga e duas instâncias da aplicação (postmortem 2022-04-12; Slack 2021-06-07,
2021-08-18). Indício no código: `app/Http/Middleware/TrustProxies.php` (`69b2887`) e rota `/health` (`3f8c39d`).

## Componentes do container `app` (C3)

| Componente | Arquivos | Responsabilidade |
|------------|----------|------------------|
| Controllers do painel | `app/Http/Controllers/{Agenda,Agendamento,Paciente,Profissional,ListaEspera,Anexo}Controller.php`, `Auth/LoginController.php`, views em `resources/views/` | telas Blade |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/{Auth,Horario,Agendamento}Controller.php`, `app/Http/Resources/AgendamentoResource.php` | `POST /auth/token`, `GET /horarios`, `GET/POST /agendamentos`, `DELETE /agendamentos/{id}` |
| Autenticação | sessão (guard web) no painel; Sanctum (`config/sanctum.php`, `HasApiTokens` em `Paciente`) na API | identidade |
| Identificação de tenant | `app/Http/Middleware/IdentificarTenant.php` (alias `tenant`), `app/Tenancy/TenantContext.php` | define a clínica do usuário/dono do token |
| Escopo de tenant | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php` | filtra e preenche `tenant_id` em todos os models da clínica |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | horários livres, usado pelo painel e pela API |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | upload para S3 (`tenants/{id}/agendamentos/{id}/{uuid}.ext`) e URL temporária |
| Criptografia | casts `encrypted` em `Paciente::cpf` e `Agendamento::notas_clinicas`; `app/Criptografia/HashCpf.php` (HMAC com `CPF_HASH_KEY`) | proteção de dados sensíveis e busca por CPF |
| Lembretes — agendamento | `app/Console/Commands/EnfileirarLembretes.php` (`lembretes:enfileirar`), `app/Console/Kernel.php` | seleciona agendamentos das próximas 24 h no fuso de cada clínica, trava no cache, despacha job |
| Lembretes — envio | `app/Jobs/EnviarLembreteAgendamento.php` (fila `notificacoes`, tries 3, timeout 30, backoff 30/120/300) | monta mensagem (inclui link de teleconsulta) e chama o canal |
| Lembretes — canais | `app/Lembretes/CanalLembrete.php`, `FabricaDeCanais.php`, `CanalComFallback.php`, `Canais/WhatsAppCloud.php`, `Canais/SmsTwilio.php`, `Canais/LogCanal.php` | WhatsApp (se `aceita_whatsapp`) → SMS; driver `log` em dev |
| Eventos | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`, `app/Providers/EventServiceProvider.php` | log de mudança de status; marca `avisado_em` na lista de espera ao cancelar (só registra no log, não envia mensagem) |
| Comandos administrativos | `relatorios:faltas` (`RelatorioFaltas.php`), `pacientes:criptografar` (`CriptografarDadosPacientes.php`) | relatório de faltas; conversão de dados legados |
| Models (Eloquent) | `app/Models/*.php` | acesso a dados |

## Modelo de dados (schema `public`, migrations em `database/migrations/`)

`tenants` (com `slug`, `timezone`; sem coluna de schema desde `827b1b7`), `users` (com `tenant_id`,
`papel`), `profissionais`, `servicos`, `disponibilidades`, `bloqueios` (com `data_fim`), `pacientes`
(`cpf` criptografado como `text`, `cpf_hash`, `senha`, `aceita_whatsapp`), `agendamentos` (status,
`lembrete_enviado_em`, `link_teleconsulta`, `convenio`, `notas_clinicas` criptografado),
`anexos`, `lista_espera` (`avisado_em`), `personal_access_tokens` (com `expires_at`),
`failed_jobs`, `password_resets`. Todas as tabelas da clínica têm `tenant_id`
(`2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`). Confira colunas exatas nas migrations
antes de escrever. Status de agendamento: confira as constantes em `app/Models/Agendamento.php`
(houve `faltou` e `realizado` em `fc66a73`).

## Interfaces públicas

- Painel web (sessão + CSRF): rotas em `routes/web.php`.
- API `/api/v1` (JSON, `auth:sanctum` + `tenant`, throttle `api`): rotas em `routes/api.php`.
- `GET /health` → `{"status":"ok"}`.
- Comandos Artisan: `lembretes:enfileirar`, `relatorios:faltas`, `pacientes:criptografar`.

## Segurança, observabilidade, escalabilidade (pontos a conferir e citar)

- Segurança: isolamento por `tenant_id` + escopo global (ADR-015); testes `tests/Feature/Tenancy/*`;
  criptografia de campo (ADR-014); URLs pré-assinadas (ADR-012); tokens Sanctum revogáveis (ADR-010);
  senhas com cast `hashed`; `TrustProxies`; nginx nega arquivos ocultos.
- Observabilidade: Sentry; logs em `stderr` (`LOG_CHANNEL=stderr` no `.env.example`); listener que loga
  mudança de status; `failed_jobs`; `/health`.
- Escalabilidade: app sem estado local (sessão no Redis, anexos no S3) → várias instâncias; fila com
  worker separado; migrations únicas (sem custo por clínica). Números de escala vêm dos rastros
  (900 clínicas em 2025-02-03, Slack #geral; maior clínica ~30 mil pacientes, 2023-06-06).

## Riscos (vão para o HLD, nunca para as ADRs)

Sugestões a conferir no código antes de afirmar:
- consultas fora do escopo global (`DB::table`, `withoutGlobalScopes`, SQL cru) podem vazar dados entre clínicas (ata 2022-05-20);
- `TenantScope` só filtra quando há contexto ativo: código sem contexto (comandos, jobs) vê todas as clínicas — confira em `app/Tenancy/TenantScope.php` e nos jobs;
- `AvisarListaEspera` só marca `avisado_em` e loga, sem enviar mensagem — confira e descreva sem opinar sobre intenção;
- dependência de dois provedores externos de mensagem e de template aprovado na Meta;
- comando `pacientes:criptografar` (migração de 2022) ainda no código;
- `docs/ARQUITETURA.md` desatualizado (agentes podem tratá-lo como vigente);
- chave `APP_KEY` e `CPF_HASH_KEY` fixas no `.env.example` (são de dev; diga isso).

## Não existe mais (não pode aparecer como atual no HLD nem no C4)

| Item | Removido em |
|------|-------------|
| Schema por clínica, `search_path`, middleware `DefinirSchemaTenant`, `GerenciadorSchemas`, `database/migrations/tenant` | `827b1b7` |
| Comandos `tenants:migrate` (`TenantsMigrate.php`) e `tenants:criar` (`CriarTenant.php`) | `827b1b7` |
| Comandos de migração única `UnificarSchemas.php` e `MigrarAnexosParaS3.php` | `d7a7363` |
| Header `X-Clinica` / `IdentificarTenantPorCabecalho` | `9356b12` |
| Comando `lembretes:enviar` síncrono, `App\Mail\LembreteConsulta` | `d79772d`, `850b301` |
| Canal de e-mail dos lembretes (`EmailCanal`), SMTP como canal | `5b4aca3` |
| Anexos no disco local `storage/app/anexos` | `1eec607` (+ `220dd2e` migração) |
| Sessão em arquivo | `4e96d46` |
| VPS única, `scripts/deploy.sh`, `scripts/crontab`, supervisor | `cad4e26` |
| Cron do servidor chamando `schedule:run` | substituído pelo contêiner `scheduler` (`d93c79b`) |
| mailhog | `9ca4b39` |
| Meilisearch / Laravel Scout | `307e564`, `c99efbb`, `a9de541` |
| php-cs-fixer | `d179407` |
