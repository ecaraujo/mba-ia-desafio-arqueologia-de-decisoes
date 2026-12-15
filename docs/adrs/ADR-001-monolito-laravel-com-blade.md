# ADR-001: Monólito PHP/Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte (CEO), Rafael Lima (CTO), Juliana Prado (desenvolvedora)
- **Relações:** nenhuma
- **Origem da data:** ata do kickoff técnico, `contexto/atas/2019-04-02-kickoff-tecnico.md`

## Contexto e problema

O MVP da Horalis precisava estar em produção para três clínicas parceiras no começo de julho de 2019, num prazo de três meses que a CEO chamou de "inegociável" (ata 2019-04-02, §1). O escopo era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples; app para o paciente estava fora do MVP (ata, §1). O time técnico era de duas pessoas, Rafael e Juliana (ata, §4).

## Fatores de decisão

- O time "domina PHP e Laravel e já entregou projetos assim" (ata, §2).
- "Com três meses de prazo, não há espaço para aprender stack nova nem para manter dois projetos (API + front)" (ata, §2).
- "As telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica" (ata, §2).

## Opções consideradas

1. Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Opção escolhida: **monólito em PHP com Laravel, telas em Blade, sem front-end separado** (ata, §2). A opção 2 foi descartada "porque ninguém do time tem experiência real com essa combinação e o prazo do MVP não comporta a curva de aprendizado" (ata, §2).

No primeiro dia do repositório o projeto foi criado com Laravel 5.8 (`c5c258b`) e o front-end do skeleton (Vue, `webpack.mix.js`, `package.json`) foi removido com a mensagem "vamos de blade puro" (`92b00f0`).

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01 (`contexto/slack/arquitetura.md`, 2019-07-01 09:00).
- Um projeto só para construir e implantar: sem build de JavaScript, cada tela é uma view Blade com um CSS simples em `public/css/painel.css` (`docs/ARQUITETURA.md`, "Visão geral").
- Quando o app do paciente veio, em 2021, a API foi criada dentro do mesmo monólito, em `routes/api.php` (`contexto/slack/arquitetura.md`, 2021-02-17 10:03; ver [ADR-009](ADR-009-api-rest-versionada-na-url.md)).

### Negativas

- Rafael registrou na ata que a escolha "pode fazer sentido rever no futuro se houver app ou front mais rico" (ata, §2): a decisão foi tomada para o contexto do MVP.
- Needs Input: as fontes não registram se a escolha foi reavaliada quando o app do paciente foi construído, nem se houve custo percebido por manter painel e API no mesmo deploy.

## Notas sobre as fontes

O `docs/ARQUITETURA.md` (julho de 2019) lista como "próximos passos" um app em React Native com API GraphQL e "separar a agenda num microsserviço em 2020". Nenhum commit implementa essas intenções e nenhuma fonte registra uma decisão sobre elas; o HEAD continua sendo um monólito Laravel (Laravel 10 e PHP 8.2 desde `40d1dc9`).

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial (laravel 5.8)), `92b00f0` (2019-04-01, remove frontend do skeleton, vamos de blade puro), `40d1dc9` (2023-07-11, upgrade para laravel 10 e php 8.2).
- Arquivos: `composer.json`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `routes/web.php`, `webpack.mix.js` (removido em `92b00f0`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (§1, §2, §4), `docs/ARQUITETURA.md`, `contexto/slack/arquitetura.md` (2019-07-01, 2021-02-17).
