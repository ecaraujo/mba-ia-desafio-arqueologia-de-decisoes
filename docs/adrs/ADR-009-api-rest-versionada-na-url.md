# ADR-009: API REST para o app do paciente, versionada na URL (`/api/v1`), dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira (com participação de Marcos Teixeira)
- **Relações:**
  - depends on [ADR-001](ADR-001-monolito-laravel-com-blade.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2021-02-17 10:16 ("vai de URL. simples") e 10:30

## Contexto e problema

Em 2021 foi fechado o escopo da primeira versão do app do paciente: "ver horários livres, marcar, ver os agendamentos e cancelar" (Rafael, `contexto/slack/arquitetura.md`, 2021-02-17 10:00). Até ali "tudo é Blade" (10:02 a 10:03). Um app publicado em loja não pode ser atualizado à força: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz, 10:10).

## Fatores de decisão

- Não quebrar o contrato com versões antigas do app: "se mudar muito, vira /api/v2 e a v1 continua viva até o pessoal atualizar" (Beatriz, 10:11).
- Facilidade de operação: versão na URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz, 10:15).

## Opções consideradas

1. REST com a versão na URL (`/api/v1/...`).
2. REST com a versão em header (Marcos: "versão no header não seria mais 'correto'?", 10:13).

**Needs Input:** o `docs/ARQUITETURA.md` (2019) listava como próximo passo um "app do paciente em React Native, consumindo uma API GraphQL". As fontes de 2021 não mencionam GraphQL nem explicam por que ele não foi adotado ou se foi considerado.

## Decisão

Opção escolhida: **REST com a versão na URL**, "vai de URL. simples" (Rafael, 10:16); "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (10:30). A API "mora no mesmo monolito, em routes/api.php" (Rafael, 10:03), o que depende da escolha do monólito Laravel ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). A autenticação está em [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md).

Implementação: `4381c6b` a `4f09b9c` (2021-03-02 a 2021-03-23); "/api/v1 em produção" em 2021-03-24 (10:05).

## Consequências

### Positivas

- O app 3.0 "continua usando /api/v1, não precisou de v2" (Beatriz, `contexto/slack/arquitetura.md`, 2023-08-01 14:30). O upgrade para Laravel 10 não mudou "nada pra fora" da API (2023-07-05 10:04 a 10:05).
- A API evoluiu sem nova versão: paginação (`1cd87ff`), dados do profissional e do serviço no agendamento (`5da94bb`), reagendamento (`09c6423`).

### Negativas

- Compromisso de manter a v1 compatível enquanto houver app antigo instalado (Beatriz, 2021-02-17 10:11).
- Painel e API compartilham o mesmo deploy e as mesmas falhas: no incidente de 2022-04-12, o app recebeu erro 500 em `GET /api/v1/agendamentos` junto com o painel (`docs/postmortems/2022-04-12-deploy-travado.md`, "Impacto").

## Evidências

- Commits: `4381c6b` (2021-03-02, feat(api): instala sanctum), `c1f87bc` (2021-03-09, horários livres do profissional), `5d1b376` (2021-03-11, agendamentos do paciente), `b267361` (2021-03-17, cancelamento pelo app), `4f09b9c` (2021-03-23, endpoints da v1), `1cd87ff` (2021-07-13, paginação), `5da94bb` (2021-10-05), `09c6423` (2024-01-16, reagendamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01), `docs/ARQUITETURA.md` ("Próximos passos"), `docs/postmortems/2022-04-12-deploy-travado.md`.
