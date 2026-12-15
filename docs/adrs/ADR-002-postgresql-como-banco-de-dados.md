# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (segundo a ata, ele "já deixou configurado")
- **Relações:** nenhuma
- **Origem da data:** ata do kickoff técnico, `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos (ata 2019-04-02, §1). A ata do kickoff registra a escolha em uma linha, entre os "outros pontos de stack": "Banco: Postgres (o Rafael já deixou configurado)" (ata, §2). O primeiro commit do repositório já configura a conexão `pgsql` no `.env.example` (`c5c258b`).

## Fatores de decisão

- **Needs Input:** as fontes não registram por que o Postgres foi escolhido. A ata apresenta a escolha como já feita pelo CTO antes da reunião, sem motivo.

## Opções consideradas

1. PostgreSQL.

**Needs Input:** as fontes não registram outras opções avaliadas. Rafael Lima, que fez a escolha, saiu da empresa em 2024-06-28 (`contexto/slack/geral.md`).

## Decisão

Opção escolhida: **PostgreSQL** (ata, §2; `c5c258b`).

**Needs Input:** o motivo da escolha e se ela foi discutida antes do kickoff.

## Consequências

### Positivas

- A decisão de isolar clínicas por schema ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)) foi implementada trocando o `search_path` da conexão do Postgres a cada requisição (`7a4da6a`; `docs/ARQUITETURA.md`, "Banco de dados e clínicas"), um recurso de schemas do Postgres.
- O banco acompanhou as atualizações do sistema: Postgres 13 (`ea99585`), 15 (`3962b4f`) e 16 (`c83bd4a`), que é a versão do `docker-compose.yml` no HEAD. Em produção, o banco passou a ser o RDS da AWS (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").

### Negativas

- Em 2020 o Postgres "já fica apertado na VPS de tarde", argumento usado para descartar a fila no banco (`contexto/slack/arquitetura.md`, 2020-02-12 10:15; ver [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).
- Needs Input: as fontes não registram consequências avaliadas no momento da escolha.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial (laravel 5.8), com `DB_CONNECTION=pgsql`), `7a4da6a` (2019-05-08, search_path no middleware), `ea99585` (2022-01-18, postgres 13 no compose), `3962b4f` (2023-04-11, redis 7 e postgres 15), `c83bd4a` (2024-05-14, postgres 16).
- Arquivos: `.env.example`, `config/database.php`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2), `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md` (2020-02-12), `contexto/LEIA-ME.md` ("Para algumas coisas, ninguém lembra o motivo").
