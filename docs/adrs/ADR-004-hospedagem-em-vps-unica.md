# ADR-004: Hospedagem em uma VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
- **Origem da data:** ata do kickoff técnico, `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Contexto e problema

O MVP precisava de um ambiente de produção para julho de 2019 (ata 2019-04-02, §1). A ata registra, entre os pontos de stack: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" e "Envio de e-mail: SMTP do provedor da VPS por enquanto" (ata, §2).

## Fatores de decisão

- **Needs Input:** as fontes não registram por que uma VPS foi escolhida. A ata apresenta a VPS como já contratada.

## Opções consideradas

1. Uma VPS única, com aplicação, banco e cron no mesmo servidor.

**Needs Input:** as fontes não registram alternativas avaliadas (outros provedores ou modelos de hospedagem).

## Decisão

Opção escolhida: **uma VPS única** (ata, §2). Segundo o `docs/ARQUITETURA.md` ("Infraestrutura"), "produção roda numa única VPS: nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor, com backup diário do banco feito pelo provedor", e o deploy é feito com `scripts/deploy.sh` (`48fa4b5`).

## Consequências

### Positivas

- Needs Input: as fontes não registram benefícios atribuídos à escolha.

### Negativas

- O Postgres "já fica apertado na VPS de tarde" (`contexto/slack/arquitetura.md`, 2020-02-12 10:15) e o SMTP da VPS "fica lento de tarde" (2020-02-11 09:22).
- O disco chegou a 85% por causa de dumps de backup antigos (`contexto/slack/arquitetura.md`, 2020-05-06 14:20).
- A fila SQS foi descartada em 2020 porque "a gente nem tá na aws" (`contexto/slack/arquitetura.md`, 2020-02-12 10:18; ver [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).
- A infraestrutura foi migrada para a AWS em 2021 e a VPS foi desligada ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)); o script de deploy da VPS foi removido em `cad4e26`.

## Evidências

- Commits: `48fa4b5` (2019-06-25, script de deploy na vps), `cad4e26` (2021-06-08, chore: remove script de deploy da vps).
- Arquivos (no histórico): `scripts/deploy.sh`, `scripts/crontab`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2), `docs/ARQUITETURA.md` ("Infraestrutura"), `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07).
