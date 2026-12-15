# Inventário de fontes

Três tipos de fonte, com pesos diferentes:

| Tipo | Prova | Não prova |
|------|-------|-----------|
| **Código no HEAD** | o que existe hoje | por que existe |
| **Histórico do git** (163 commits, 2019-04-01 → 2026-11-26, autores Rafael Lima, Juliana Prado, Marcos Teixeira, Beatriz Nogueira, Thiago Fonseca, Camila Rocha) | o que mudou e quando | o motivo (quase não há corpo de commit; só os 3 reverts têm) |
| **Rastros** (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`) | o porquê, as alternativas | que o que dizem ainda vale; são incompletos e às vezes se contradizem |

Comandos úteis:

```bash
git log --reverse --format='%h %ad %an | %s' --date=short     # linha do tempo completa
git show --stat <hash>                                         # arquivos de um commit
git show <hash>:<caminho>                                      # arquivo como era naquele commit
git log --format='%h %ad %s' --date=short -- <caminho>         # vida de um arquivo
git log --diff-filter=D --name-only --format='%h %ad %s' --date=short  # o que foi apagado
```

## Rastros, um por um

### `contexto/LEIA-ME.md` (2026-10-02, Camila Rocha)
Leia primeiro. Avisa que o material é **incompleto**, que há decisões que aparecem
**só depois de tomadas**, que para algumas "ninguém lembra o motivo" e que mensagens de
chat são "de memória". Use como justificativa geral para `Needs Input`.

### `contexto/atas/2019-04-02-kickoff-tecnico.md` (ata formal, Juliana Prado)
Fonte primária e contemporânea. Decide e justifica:
- **Monólito PHP/Laravel com Blade**, sem front separado. Motivos: domínio do time,
  prazo de 3 meses, telas simples. Alternativa descartada: **Node + SPA React**.
- **Um schema por clínica** (`clinica_<slug>`). Motivo: orientação do advogado (LGPD,
  dados sensíveis). Alternativa descartada: **coluna `clinica_id`** (risco de vazamento).
- Cita **sem justificar**: Postgres ("o Rafael já deixou configurado"), **VPS** contratada
  pelo Rafael, SMTP do provedor, **lembretes por comando agendado no cron**.

### `contexto/emails/2022-05-03-dpo-criptografia.md` (thread de e-mail)
- 2022-05-03: DPO (Paula Mendes) orienta **criptografia em nível de campo** de CPF e
  notas clínicas, **hash com chave** do CPF para busca, e unificar **só depois**.
  Descarta explicitamente a "criptografia em repouso do banco gerenciado" como suficiente.
- 2022-05-04: Rafael aceita ("Vamos fazer a criptografia… antes de qualquer unificação").

### `contexto/atas/2022-05-20-reuniao-tenancy.md` (ata formal, Marcos Teixeira)
Fonte mais rica do repositório. Avalia 4 opções de multi-tenancy:
(a) manter schemas + migrations em paralelo, (b) um banco por clínica, (c) schema único
com RLS, (d) **schema único com `tenant_id` + escopo global** (escolhida).
Motivo registrado: **deploy** (tempo de migration e estado misto).
Frase-chave: economia de RDS "**Não foi motivo da escolha**; Rafael pediu para não vender
a mudança internamente como economia". Condição: criptografia de campos antes.

### `docs/postmortems/2022-04-12-deploy-travado.md` (Thiago Fonseca, 2022-04-14)
Gatilho da reunião de tenancy. Descreve a **infra de produção em 2022**: RDS (uma
instância), duas instâncias da app atrás de balanceador, contêiner de worker, ElastiCache
(fila e sessões), Sentry, pipeline de deploy. Útil para o HLD (produção), mas é de 2022:
confira no código o que ainda vale.

### `contexto/slack/arquitetura.md` (#arquitetura, 2019-05 → 2025-03)
Discussões técnicas com motivo e alternativas:

| Data | Assunto |
|------|---------|
| 2019-06-03 | lembrete por e-mail "por enquanto síncrono mesmo, são 3 clínicas" |
| 2020-02-11/12 | lembrete duplicado → **fila Redis + worker dedicado**; descarta `withoutOverlapping` sozinho, driver `database` (polling/lock no Postgres, dúvida de schema) e SQS (não estavam na AWS) |
| 2020-03-10 | faltas → **SMS via Twilio**; descarta "ficar só no e-mail"; **interface `CanalLembrete`**; WhatsApp "burocrático" |
| 2021-02-17 | **API REST com versão na URL `/api/v1`** (alternativa: versão no header); **Sanctum** (alternativa: JWT `tymon/jwt-auth`, difícil de revogar) |
| 2021-02-18 | token no schema da clínica, header `X-Clinica` (**mudou depois**: `9356b12`) |
| 2021-06-07 | "a migração da VPS pra AWS **terminou** na sexta" — anúncio sem discussão |
| 2021-08-10 | 2ª instância quebra anexos e sessão → **anexos no S3 com URL pré-assinada** e **sessão no Redis** |
| 2022-04-12 | incidente do `tenants:migrate` |
| 2022-06-27 | janela de migração do schema único concluída |
| 2023-07-05 | Laravel 10 + PHP 8.2; `composer.lock` passa a ser versionado |
| 2023-08-01 | app 3.0 continua em `/api/v1` |
| 2024-03-12 | ajuste de timeout/tries/backoff do job (tuning) |
| 2025-03-11 | entrypoint do compose espera o Postgres e roda migrate/seed |

Ruído (não é arquitetura): convenção de branch, deploy na sexta, backup da VPS, revisão de PR.

### `contexto/slack/geral.md` (#geral, recorte 2022 →)

| Data | Assunto |
|------|---------|
| 2022-11-08 | bug de fuso: lembretes 3h adiantados (hotfix `81c9949`) |
| 2023-01-10 | troca php-cs-fixer → Pint |
| 2023-05-09 → 06-06 | **POC Scout + Meilisearch, revertida** |
| 2023-09-12 | **WhatsApp Cloud API como canal principal, SMS fallback**; descarta "só SMS" (custo, leitura) e **BSP** (custo e mais um intermediário com dado de paciente) |
| 2023-10-17 | Helena: "a unificação do banco foi pra economizar no RDS", Thiago confirma — **diverge da ata de 2022-05-20** |
| 2023-12-19 / 2024-06-28 | saída de Juliana e Rafael |

### `docs/ARQUITETURA.md` (Rafael, "última atualização: julho de 2019")
Retrato de **2019**, hoje **desatualizado em quase tudo**: schema por clínica, middleware
`DefinirSchemaTenant`, `tenants:migrate`, `tenants:criar`, `database/migrations/tenant`,
`lembretes:enviar` síncrono via SMTP, anexos em disco local, sessão em arquivo, VPS única,
`scripts/deploy.sh`, mailhog. Seção "Próximos passos" (React Native + **GraphQL**,
microsserviço da agenda em 2020) são **intenções nunca executadas**, não decisões.
Use como evidência das decisões de 2019 e como exemplo de fonte que um agente trataria,
erroneamente, como vigente.

## Armadilhas conhecidas (onde a IA tende a errar)

1. Tratar `docs/ARQUITETURA.md` como estado atual.
2. Adotar "economia de RDS" como motivo da unificação (vem de conversa informal de 2023,
   contradita pela ata formal de 2022).
3. Repetir o header `X-Clinica` da conversa de 2021 como mecanismo atual (o HEAD
   identifica o tenant pelo usuário/dono do token: `app/Http/Middleware/IdentificarTenant.php`).
4. Dizer que há lembrete por e-mail hoje (canal removido em `5b4aca3`; `config/lembretes.php`
   só tem `whatsapp` e `sms`; `MAIL_MAILER=log`).
5. Inventar o motivo da ida para a AWS, da escolha do Postgres ou da VPS.
6. Registrar a POC do Meilisearch como ADR `Rejected` (é experimento, não decisão estável).
7. Inventar hashes plausíveis. Copie sempre do `git log`.
8. Datar a ADR com a data de implementação final quando o rastro citado tem outra data
   (a data tem de bater com algo citado na própria ADR).
