# ADR-010: Autenticação da API com Laravel Sanctum (token opaco por dispositivo)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - relates to [ADR-009](ADR-009-api-rest-versionada-na-url.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2021-02-17 10:27 a 10:30

## Contexto e problema

A API do app do paciente ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes. Era preciso conseguir derrubar o acesso: "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?" (Juliana, `contexto/slack/arquitetura.md`, 2021-02-17 10:24).

## Fatores de decisão

- Revogação simples de acesso (Juliana, 10:24).
- Evitar reinventar sessão sobre JWT (Rafael, 10:27).
- Menos dependência de terceiros: Sanctum "é oficial do laravel" (Beatriz, 10:28).

## Opções consideradas

1. JWT com `tymon/jwt-auth`, que Beatriz usava no emprego anterior (10:20), com blacklist no cache ou token curto com refresh (10:25).
2. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Opção escolhida: **Sanctum, com um token por dispositivo** (Rafael, 10:30). "Token opaco guardado no banco, revogar é apagar a linha" (Rafael, 10:27). A opção 1 foi descartada porque "jwt stateless é chato de revogar" (Juliana, 10:24) e as saídas propostas fariam "a gente reinventa[r] sessão em cima de jwt" (Rafael, 10:27).

Implementação: `4381c6b` (instala Sanctum) e `e75f608` (login do paciente por token). No HEAD, `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e nome do dispositivo e devolve um token Bearer (`app/Http/Controllers/Api/V1/AuthController.php`).

## Consequências

### Positivas

- Revogação por exclusão da linha em `personal_access_tokens` (Rafael, 10:27).
- Sem dependência de pacote de terceiros para autenticação (Beatriz, 10:28).

### Negativas

- Os tokens ficam no banco, o que levantou a dúvida de em qual schema a tabela ficaria quando havia um schema por clínica (Beatriz, 2021-02-18 15:12). A solução de 2021 foi o app enviar o slug da clínica no login e no header `X-Clinica` (Rafael, 2021-02-18 15:20). Com o schema único ([ADR-015](ADR-015-schema-unico-com-tenant-id.md)), o header foi abandonado e a clínica passou a ser a do dono do token (`9356b12`).
- Needs Input: as fontes não registram uma política de expiração de tokens; no HEAD, `config/sanctum.php` tem `'expiration' => null`, e uma coluna `expires_at` foi adicionada no upgrade para Laravel 10 (`40d1dc9`).

## Evidências

- Commits: `4381c6b` (2021-03-02, feat(api): instala sanctum), `e75f608` (2021-03-04, feat(api): login do paciente por token), `7e10085` (2021-04-20, senha do app na ficha do paciente), `9356b12` (2022-07-12, fix(api): tenant identificado pelo dono do token), `40d1dc9` (2023-07-11).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-02-18).
