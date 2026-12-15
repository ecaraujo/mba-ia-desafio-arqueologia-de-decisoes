# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2021-08-10 11:06

## Contexto e problema

No mesmo dia em que os anexos sumiam com a segunda instância ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)), havia "gente sendo deslogada do nada" (Thiago, `contexto/slack/arquitetura.md`, 2021-08-10 10:46). A sessão do painel ficava em arquivo, em `storage/framework/sessions`: "trocou de instância, perdeu a sessão" (Juliana, 10:47). O `docs/ARQUITETURA.md` ("Autenticação") registra a sessão "padrão do Laravel, em arquivo".

## Fatores de decisão

- Rodar com mais de uma instância da aplicação (2021-08-10 10:46 a 10:50).
- Reaproveitar a infraestrutura existente: o Redis "que a gente já tem no ElastiCache" (Rafael, 11:06), introduzido para a fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)).

## Opções consideradas

1. Sessão no Redis.

**Needs Input:** as fontes não registram alternativas avaliadas (por exemplo, sessão no banco ou afinidade de sessão no balanceador).

## Decisão

Opção escolhida: **sessão no Redis**, "no mesmo movimento" da ida dos anexos para o S3 (Rafael, 11:06): "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (11:13). Implementado em `4e96d46`, que também passou o cache para o Redis (`config/cache.php`).

## Consequências

### Positivas

- Com anexos no S3 e sessão no Redis, as duas instâncias voltaram ao balanceador (`contexto/slack/arquitetura.md`, 2021-08-18 08:50).

### Negativas

- O Redis passa a guardar o estado de login do painel, além da fila; o postmortem de 2022 registra o ElastiCache "para fila e sessões" (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").
- Needs Input: as fontes não registram consequências avaliadas no momento da decisão.

## Evidências

- Commits: `4e96d46` (2021-08-17, feat: sessões no redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10, 2021-08-18), `docs/ARQUITETURA.md` ("Autenticação", estado anterior), `docs/postmortems/2022-04-12-deploy-travado.md`.
