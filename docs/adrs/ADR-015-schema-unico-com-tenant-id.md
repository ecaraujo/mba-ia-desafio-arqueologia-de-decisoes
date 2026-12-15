# ADR-015: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)
- **Origem da data:** ata `contexto/atas/2022-05-20-reuniao-tenancy.md`

## Contexto e problema

Em 2022-04-12, uma release que criava uma coluna e um índice em `agendamentos` fez o `tenants:migrate` levar cerca de 5h30 para passar pelos 380 schemas de clínica; enquanto isso, o código novo já estava no ar e as clínicas ainda não migradas recebiam erro 500 no painel e no app (`docs/postmortems/2022-04-12-deploy-travado.md`). Uma das ações do postmortem foi "Avaliar o modelo de multi-tenancy (responsável: Rafael)".

Na reunião de 2022-05-20, Rafael listou os dois problemas que qualquer opção precisava resolver (ata, "Contexto"):
1. o tempo de migration cresce com o número de clínicas (380 na época, previsão de passar de 600 até o fim de 2023);
2. durante o deploy há um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Fatores de decisão

- Tempo de deploy independente do número de clínicas (ata, opção d).
- Fim do estado misto durante o deploy (ata, opção d).
- Manter o isolamento entre clínicas sem a separação física, com as condições da DPO ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)).
- Pool de conexões e domínio técnico do time (ata, opção c).

## Opções consideradas

1. **(a) Manter um schema por clínica, com migrations em paralelo.** Protótipo da Juliana: 8 processos reduziriam 5h30 para perto de 50 minutos.
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.**

## Decisão

Opção escolhida: **(d) schema único com `tenant_id` e escopo global** (ata, opção d). Ela envolve:
- `tenant_id` em todas as tabelas da clínica;
- a trait `BelongsToTenant`, que aplica o escopo global e preenche o campo na criação;
- um middleware que identifica a clínica do usuário ou do token;
- jobs que carregam o tenant;
- o fim do `tenants:migrate`, com volta ao `php artisan migrate` normal.

Motivo: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto" (ata).

Opções descartadas (ata):
- **(a):** "Só reduz o tempo; não muda a natureza do problema". O tempo continua crescendo, o estado misto continua e o paralelismo é limitado pela carga do banco; índices em paralelo "podem derrubar o desempenho para todos" (Thiago).
- **(b):** "Piora o problema de migração" (380 bancos, uma conexão para cada) e complica custo e gestão de conexões; "o limite de conexões do RDS já é uma preocupação".
- **(c):** "Conflita com o pool de conexões": uma requisição poderia herdar a variável de sessão de outra e enxergar dados de outra clínica. Além disso, "ninguém do time domina RLS". Rafael registrou que a ideia "pode ser revisitada se o time ganhar experiência".

Condição registrada na ata: "A unificação só começa depois que estiver em produção a criptografia de campos pedida pela DPO" ([ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)).

Implementação:
- escopo global (`396964c`);
- middleware `IdentificarTenant` (`e75b0d0`);
- tabelas no `public` com `tenant_id` (`08fab1a`);
- cópia dos dados (`f60eb60`);
- testes de isolamento (`f61f605`);
- remoção do schema por clínica (`827b1b7`).

A janela de migração em produção terminou em 2022-06-27, "contagens batendo em todas as tabelas" (`contexto/slack/arquitetura.md`, 2022-06-27 09:10). Na API, o header de clínica deu lugar à clínica do dono do token (`9356b12`).

## Divergência entre fontes sobre o motivo

| Fonte | O que diz |
|-------|-----------|
| Ata de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`) | O motivo é o deploy. Sobre a economia de RDS citada por Thiago: "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy." |
| Slack #geral, 2023-10-17 15:00 a 15:05 (`contexto/slack/geral.md`) | Helena, montando apresentação para o conselho: "a unificação do banco foi pra economizar no RDS". Thiago responde: "sim, a conta caiu bastante depois disso". |

**Fonte adotada: a ata de 2022-05-20.** Ela é um registro formal, escrito no dia da decisão por um participante, com todos os cinco decisores presentes. Ela trata exatamente desse ponto e o descarta de forma explícita. A mensagem de 2023 é informal e foi escrita 17 meses depois por quem não participou da reunião (Helena não está na lista de participantes). A resposta de Thiago confirma que o custo caiu, não que esse foi o motivo. O `contexto/LEIA-ME.md` avisa que mensagens de chat são escritas "no calor do momento e nem sempre [são] precisa[s]". A queda de custo fica registrada abaixo como consequência, prevista na ata como "efeito colateral bem-vindo".

## Consequências

### Positivas

- O `php artisan migrate` roda uma vez só, sem estado misto entre clínicas (ata; no HEAD não existe mais `tenants:migrate`).
- Menos conexões e menos metadados; "provavelmente dá para usar uma instância de RDS menor" (Thiago, na ata, como efeito colateral). Em 2023, "a conta caiu bastante depois disso" (Thiago, `contexto/slack/geral.md`, 2023-10-17 15:04).

### Negativas

- Risco registrado na ata: "uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica". Mitigações da ata: testes de isolamento entre clínicas e revisão obrigatória desses usos (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`).
- "A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro" (ata), mitigado pela [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md).
- A reescrita do comando de lembretes na unificação comparava horários em UTC com horários gravados no fuso de Brasília, e os lembretes passaram a sair 3 horas adiantados. O bug foi corrigido em 2022-11-08 (`contexto/slack/geral.md`, 2022-11-08 21:52 a 23:41; `81c9949`).

## Evidências

- Commits: `396964c` (2022-06-07, escopo global de tenant nos models), `e75b0d0` (2022-06-08, middleware IdentificarTenant), `08fab1a` (2022-06-09, tabelas da clínica no schema public com tenant_id), `f60eb60` (2022-06-14, comando para copiar os dados dos schemas), `f61f605` (2022-06-21, testes de isolamento entre clínicas), `827b1b7` (2022-06-28, remove schema por clínica), `9356b12` (2022-07-12, tenant identificado pelo dono do token), `d7a7363` (2022-08-09, remove comandos de migração já executados), `81c9949` (2022-11-08, lembretes saindo 3h adiantados).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/UnificarSchemas.php` (no histórico).
- Rastros: `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-04-12, 2022-05-20, 2022-06-27), `contexto/slack/geral.md` (2022-11-08, 2023-10-17), `contexto/LEIA-ME.md`.
