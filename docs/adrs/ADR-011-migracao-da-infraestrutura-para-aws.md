# ADR-011: Migração da infraestrutura de produção da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é de Rafael Lima; as fontes não dizem quem decidiu)
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2021-06-07 09:35

## Contexto e problema

A produção rodava numa VPS única ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)). Em 2021-06-07, Rafael registrou no #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`, 2021-06-07 09:35).

É a única menção à migração nas fontes. Não há discussão anterior, ata ou e-mail. O `contexto/LEIA-ME.md` avisa que "há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas".

## Fatores de decisão

- **Needs Input:** por que a empresa saiu da VPS e por que escolheu a AWS. Os problemas da VPS registrados em 2020 (Postgres apertado à tarde, SMTP lento, disco cheio de backups; ver [ADR-004](ADR-004-hospedagem-em-vps-unica.md)) **não** são ligados à migração por nenhuma fonte. A frase de 2020 "se um dia a gente for pra lá a gente revê" (Rafael, 2020-02-12 10:19) fala da fila, não do motivo da migração.

## Opções consideradas

1. AWS com serviços gerenciados (RDS, ElastiCache), aplicação e worker.

**Needs Input:** as alternativas avaliadas (outros provedores de nuvem, VPS maior, outra configuração na AWS) e quando a decisão foi tomada.

## Decisão

Opção registrada: **produção na AWS, com Postgres no RDS, Redis no ElastiCache, aplicação e worker** (`contexto/slack/arquitetura.md`, 2021-06-07 09:35). Os commits do período preparam e encerram a mudança: configuração para rodar atrás de balanceador de carga (`69b2887`, `TrustProxies`), remoção do script de deploy e do supervisor da VPS (`cad4e26`) e o scheduler em contêiner próprio, no lugar do cron do servidor (`d93c79b`). A rota de health check entrou na mesma época (`3f8c39d`).

Em 2022, o postmortem descreve a produção como RDS (uma instância), duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões e um deploy por pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").

## Consequências

### Positivas

- Permitiu uma segunda instância da aplicação atrás do balanceador (`contexto/slack/arquitetura.md`, 2021-08-10 09:12), depois que anexos e sessões deixaram de ficar no disco local ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md), [ADR-013](ADR-013-sessoes-no-redis.md)).
- O banco gerenciado tem criptografia de disco ativada (e-mail da DPO, `contexto/emails/2022-05-03-dpo-criptografia.md`, item 2).

### Negativas

- A segunda instância expôs estado local: anexos sumindo e usuários deslogados (`contexto/slack/arquitetura.md`, 2021-08-10 10:40 a 10:47).
- O limite de conexões do RDS "já é uma preocupação" em 2022 (`contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b).
- Needs Input: custo e consequências avaliadas no momento da decisão.

## Evidências

- Commits: `69b2887` (2021-05-11, configuração para rodar atrás do load balancer), `cad4e26` (2021-06-08, remove script de deploy da vps), `d93c79b` (2021-06-15, scheduler em contêiner próprio), `3f8c39d` (2021-06-22, rota de health check).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `routes/web.php`, `scripts/deploy.sh` (no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07, 2021-08-10), `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/atas/2022-05-20-reuniao-tenancy.md`, `contexto/LEIA-ME.md`.
