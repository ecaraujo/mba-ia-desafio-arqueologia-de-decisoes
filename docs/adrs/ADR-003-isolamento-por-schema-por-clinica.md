# ADR-003: Isolamento das clínicas por schema (um schema por clínica)

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:**
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id.md)
- **Origem da data:** ata do kickoff técnico, `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Contexto e problema

O sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou "que os dados de cada clínica fiquem isolados uns dos outros da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra" (ata 2019-04-02, §3).

## Fatores de decisão

- Orientação jurídica de isolamento forte entre clínicas (ata, §3).
- Evitar que uma consulta sem filtro mostre dados de outra clínica (ata, §3).

## Opções consideradas

1. Um schema por clínica no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada um.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção escolhida: **um schema por clínica**. A aplicação identifica a clínica pelo usuário logado e aponta para o schema certo em cada requisição (ata, §3). A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata, §3).

Implementação (`docs/ARQUITETURA.md`, "Banco de dados e clínicas"): o schema `public` guarda `tenants` e `users`; cada clínica tem seu schema; o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public` (`7a4da6a`); as migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `tenants:migrate` (`797ec44`); clínica nova com `tenants:criar` (`47031f4`).

## Consequências

### Positivas

- "Um filtro esquecido numa consulta não tem como mostrar o paciente de outra clínica" (`docs/ARQUITETURA.md`).

### Negativas

- Rafael anotou na ata que seria preciso "um jeito de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entrar" (ata, §3).
- Toda migration de tabela da clínica precisa ir para `database/migrations/tenant`; "se for para a pasta normal, a tabela é criada só no `public` e a tela quebra" (`docs/ARQUITETURA.md`).
- O tempo de migração cresce com o número de clínicas. Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, e as clínicas ainda não migradas receberam erro 500 durante esse tempo (`docs/postmortems/2022-04-12-deploy-travado.md`). Em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos (postmortem, "Causa raiz").
- O incidente levou à reavaliação do modelo e à substituição por schema único com `tenant_id` ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)); o schema por clínica foi removido em `827b1b7`.

## Evidências

- Commits: `3b304c1` (2019-05-06, wip tenancy), `7a4da6a` (2019-05-08, schema por clinica: migrations da clinica separadas e search_path no middleware), `797ec44` (2019-05-10, comando tenants:migrate), `47031f4` (2019-05-17, comando pra criar clinica nova), `827b1b7` (2022-06-28, refactor: remove schema por clínica).
- Arquivos (no histórico): `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (§3), `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md` (2019-05-14), `docs/postmortems/2022-04-12-deploy-travado.md`.
