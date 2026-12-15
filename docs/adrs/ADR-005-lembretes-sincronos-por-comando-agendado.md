# ADR-005: Lembretes enviados de forma síncrona por comando agendado

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md)
- **Origem da data:** commit `2187466` (2019-06-04, lembrete de consulta por email)

## Contexto e problema

O lembrete do atendimento por e-mail fazia parte do escopo do MVP (ata 2019-04-02, §1). A ata já previa "Lembretes: comando agendado no cron (detalhes com a Juliana)" (ata, §2). O MVP atendia três clínicas.

## Fatores de decisão

- Volume pequeno: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, `contexto/slack/arquitetura.md`, 2019-06-03 15:42).

## Opções consideradas

1. Comando agendado que seleciona os agendamentos e envia cada e-mail na hora, de forma síncrona.

**Needs Input:** as fontes não registram outras opções avaliadas em 2019. O "por enquanto" de Rafael indica que a solução era vista como provisória, mas não há registro de qual alternativa foi cogitada.

## Decisão

Opção escolhida: **comando `lembretes:enviar` agendado no `app/Console/Kernel.php` para rodar a cada 10 minutos, chamado pelo cron do servidor via `schedule:run`**, que "passa por todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não tiveram lembrete, envia o e-mail na hora (de forma síncrona, pelo SMTP configurado no `.env`) e grava `lembrete_enviado_em`" (`docs/ARQUITETURA.md`, "Lembretes"; `2187466`).

## Consequências

### Positivas

- Nenhum componente novo além do cron e do SMTP já previstos na ata (ata, §2).

### Negativas

- Em fevereiro de 2020 o comando levou 14 minutos para rodar; como o cron o chamava a cada 10 minutos, duas execuções pegavam os mesmos agendamentos e pacientes recebiam o lembrete duas ou três vezes (`contexto/slack/arquitetura.md`, 2020-02-11 09:14 a 09:16).
- "O envio é síncrono, uma conexão smtp por e-mail, e o smtp da VPS fica lento de tarde" (Juliana, 2020-02-11 09:22).
- O envio saiu de dentro do comando com a fila de [ADR-006](ADR-006-fila-redis-com-worker-dedicado.md); o comando virou `lembretes:enfileirar` (`d79772d`).

## Evidências

- Commits: `2187466` (2019-06-04, lembrete de consulta por email), `4115d91` (2019-07-05, nao mandar lembrete pra agendamento cancelado), `d79772d` (2020-02-17, lembretes:enviar vira lembretes:enfileirar).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (no histórico), `app/Mail/LembreteConsulta.php` (no histórico), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (§1, §2), `contexto/slack/arquitetura.md` (2019-06-03, 2020-02-11), `docs/ARQUITETURA.md` ("Lembretes").
