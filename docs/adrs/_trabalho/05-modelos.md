# Modelos

## 1. ADR (MADR, em português, status e relações nos termos do curso)

Nome do arquivo: `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` (sem acentos, minúsculas).

````markdown
# ADR-015: Schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Marcos Teixeira (proposta); participantes da reunião de 2022-05-20
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas.md)
- **Origem da data:** ata `contexto/atas/2022-05-20-reuniao-tenancy.md`

## Contexto e problema

<o que forçou a decisão, com citação curta das fontes e referência a elas>

## Fatores de decisão

- <fator> (fonte)

## Opções consideradas

1. <opção A>
2. <opção B>
3. <opção escolhida>

## Decisão

Opção escolhida: "<opção>", porque <motivo tirado da fonte> (fonte).

## Consequências

### Positivas

- <consequência> (fonte)

### Negativas

- <consequência> (fonte)

## Divergência entre fontes        <!-- só quando houver -->

| Fonte | O que diz |
|-------|-----------|
| … | … |

**Fonte adotada:** <qual> — <por quê>.

## Needs Input                     <!-- só quando houver; pode ser inline também -->

- **Needs Input:** <pergunta objetiva sobre o que falta saber> — <por que as fontes não respondem>.

## Evidências

- Commits: `396964c` (2022-06-07, feat: escopo global de tenant nos models), …
- Arquivos: `app/Tenancy/BelongsToTenant.php`, …
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, …
````

Regras do modelo:
- Os campos **Status** e **Data** são obrigatórios em todas as ADRs.
- Sem relação → escreva `- **Relações:** nenhuma`.
- Quando a fonte não traz alternativas, a seção "Opções consideradas" fica com
  `Needs Input: as fontes não registram alternativas avaliadas` (não invente opções).
- Hashes sempre entre crases e com data e assunto ao lado: facilita a conferência e evita
  hash inventado.
- Citações de rastro: arquivo + data da mensagem (ex.: `contexto/slack/arquitetura.md`, 2020-02-12 10:15).

## 2. Índice `docs/adrs/README.md`

````markdown
# Decisões arquiteturais da Horalis

<parágrafo: o que é, como foi reconstruído, legenda de status, o que significa Needs Input>

## ADRs

| Nº | Título | Status | Data | Arquivo |
|----|--------|--------|------|---------|
| 001 | Monólito Laravel com telas em Blade | Accepted | 2019-04-02 | [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| … | | | | |

## Linha do tempo

```mermaid
timeline
    title Decisões arquiteturais da Horalis
    2019 : ADR-001 Monólito Laravel + Blade
         : ADR-002 PostgreSQL
    2020 : ADR-006 Fila Redis
```

## Relações entre as ADRs

```mermaid
flowchart LR
    ADR003["ADR-003 Schema por clínica<br/>(Superseded)"]
    ADR015["ADR-015 Schema único com tenant_id"]
    ADR015 -- supersedes --> ADR003
```

## Candidatos avaliados que não viraram ADR

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|---------------------------|
| … | … | … |
````

Cuidados com o Mermaid no GitHub:
- IDs sem hífen (`ADR003`), rótulos entre aspas; use `<br/>` para quebrar linha.
- Rótulos de aresta sem parênteses ou aspas: `-- depends on -->`.
- `timeline` renderiza no GitHub; se der problema, troque por `gantt` ou por uma tabela +
  `flowchart` (a tabela da seção ADRs já é linha do tempo).
- **Uma seta por par**, e o conjunto de setas = conjunto de relações dos metadados.
- Confira a renderização no GitHub depois do push (ou em https://mermaid.live).

## 3. HLD `docs/HLD.md` (seções obrigatórias)

```markdown
# HLD — Horalis (estado em <data>, commit <hash do HEAD do base>)

## 1. Objetivo técnico
## 2. Arquitetura geral            (diagrama simples ou link para docs/c4/)
## 3. Componentes
## 4. Fluxo de requisição          (painel; API do app; lembrete: scheduler → fila → worker → canal)
## 5. Modelo de dados
## 6. Interfaces públicas
## 7. Escalabilidade
## 8. Segurança
## 9. Observabilidade
## 10. Riscos
## Fontes e limites deste documento  (o que é código, o que é rastro, o que não é verificável)
```

Cada escolha com ADR vigente leva link: `([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id.md))`.
Linke só ADRs **Accepted**. ADRs Superseded só podem aparecer como histórico, nunca como estado atual.

## 4. C4 PlantUML

Use a biblioteca padrão embutida no PlantUML (funciona offline com o `plantuml.jar`):

```plantuml
@startuml horalis-c1
!include <C4/C4_Context>

title Horalis - Diagrama de Contexto (C1)

Person(equipe, "Equipe da clínica", "Recepção, profissionais e administradores")
Person(paciente, "Paciente", "Marca consultas pelo app e recebe lembretes")
System(horalis, "Horalis", "SaaS de agendamento para clínicas")
System_Ext(app, "App do paciente", "Aplicativo mobile")
System_Ext(whatsapp, "WhatsApp Cloud API", "Meta")
System_Ext(twilio, "Twilio", "SMS")
System_Ext(sentry, "Sentry", "Rastreamento de erros")

Rel(equipe, horalis, "Usa o painel", "HTTPS")
Rel(paciente, app, "Usa")
Rel(app, horalis, "Consome a API /api/v1", "HTTPS/JSON")
Rel(horalis, whatsapp, "Envia lembretes", "HTTPS")
Rel(horalis, twilio, "Envia lembretes (fallback)", "HTTPS")
Rel(whatsapp, paciente, "Entrega lembrete")
Rel(twilio, paciente, "Entrega SMS")
Rel(horalis, sentry, "Envia erros", "HTTPS")

SHOW_LEGEND()
@enduml
```

- C2: `!include <C4/C4_Container>`, `System_Boundary(horalis, "Horalis") { Container(...) ContainerDb(...) ContainerQueue(...) }`.
  **Toda** `Rel` do C2 tem o 4º argumento com tecnologia/protocolo (FastCGI, SQL/TCP, RESP, HTTPS…).
- C3: `!include <C4/C4_Component>`, `Container_Boundary(app, "Aplicação Laravel") { Component(...) }`,
  com containers vizinhos (postgres, redis, s3, worker/scheduler) fora da fronteira.
- Um `@startuml`/`@enduml` por arquivo. Nomes: `horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`.
- Compile **logo após** escrever o C1 (ver `06-checklist-validacao.md`).
