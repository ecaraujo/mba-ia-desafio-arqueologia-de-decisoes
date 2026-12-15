# Pacote de trabalho do agente desenvolvedor

> Pasta de artefatos intermediários do desafio "Arqueologia de Decisões".
> Fica em `docs/adrs/_trabalho/` de propósito: o enunciado só permite mudanças em
> `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`, e só os arquivos
> `docs/adrs/ADR-NNN-*.md` **diretamente** em `docs/adrs/` são avaliados como ADR.
> Nada aqui dentro conta como ADR.

## Missão em uma frase

Reconstruir, a partir do código, do histórico do git e dos rastros, as decisões
arquiteturais da Horalis (2019–2025) como ADRs em MADR, o índice delas, o HLD e o
C4 (níveis 1–3) do sistema **como está no HEAD**, e o README do processo,
**sem inventar nada**. O que não tem prova vira `Needs Input`.

## Ordem de leitura deste pacote

| # | Arquivo | Para quê |
|---|---------|----------|
| 0 | este arquivo | regras invioláveis, entregáveis, fluxo de trabalho |
| 1 | [01-inventario-de-fontes.md](01-inventario-de-fontes.md) | o que cada fonte prova, quanto vale e onde ela está desatualizada |
| 2 | [02-mapa-de-decisoes.md](02-mapa-de-decisoes.md) | as 16 ADRs planejadas, com datas, evidências, relações, Needs Input e divergências |
| 3 | [03-candidatos-descartados.md](03-candidatos-descartados.md) | o que foi avaliado e **não** vira ADR (regra dos 3 Es) |
| 4 | [04-estado-atual-head.md](04-estado-atual-head.md) | fatos do HEAD para o HLD e o C4, e a lista do que **não existe mais** |
| 5 | [05-modelos.md](05-modelos.md) | modelos de ADR (MADR), índice, HLD e esqueletos PlantUML C4 |
| 6 | [06-checklist-validacao.md](06-checklist-validacao.md) | critérios de aceite traduzidos em comandos |
| 7 | [07-diario-de-bordo.md](07-diario-de-bordo.md) | onde registrar prompts e erros da IA (matéria-prima do README) |

O enunciado completo está em `README.md` da raiz no commit `683762f` (e em
`docs/enunciado.md`, que **não está versionado**: veja a regra R6).

## Entregáveis (e só eles)

```
README.md                      # substitui o enunciado pela história do trabalho
docs/
├── adrs/
│   ├── README.md              # índice: tabela, linha do tempo, Mermaid, descartados
│   ├── ADR-001-....md … ADR-016-....md
│   └── _trabalho/             # este pacote (permitido, não avaliado como ADR)
├── HLD.md
└── c4/
    ├── horalis-c1.puml
    ├── horalis-c2.puml
    └── horalis-c3.puml
```

## Regras invioláveis

- **R1. Não toque em nada fora das quatro áreas permitidas.** Código, `docker-compose.yml`,
  `.env.example`, testes, `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/` ficam
  exatamente como estão. Se uma fonte estiver errada, registre isso na ADR ou no HLD.
- **R2. Histórico intacto.** Nada de `rebase`, `squash`, `commit --amend` em commits do
  base, `push --force`. Seus commits entram por cima de `683762f`.
- **R3. Todo hash citado existe** (`git cat-file -e <hash>`) e **todo caminho citado existe**
  no HEAD ou em algum commit da `main` (`git log main --oneline -- <caminho>` não vazio).
  Use hashes abreviados de 7 caracteres copiados do `git log`, nunca digitados de memória.
- **R4. Nenhum porquê sem fonte.** Toda afirmação de motivo, alternativa ou consequência
  precisa apontar para um rastro (`contexto/…`, `docs/ARQUITETURA.md`, `docs/postmortems/…`)
  ou para um commit. Sem fonte → `Needs Input: <o que falta saber>`.
- **R5. ADR não opina.** Não registra decisão nova nem avaliação sua sobre as antigas.
  Riscos e problemas que você enxergar vão para a seção **Riscos** do `docs/HLD.md`.
- **R6. `docs/enunciado.md` não pode ser commitado.** Ele está fora das áreas permitidas e
  faria o `git diff --stat <base> main -- . ':!docs/adrs' …` listar um arquivo. Não faça
  `git add .` nem `git add -A`; adicione caminhos explícitos. Antes do commit final, remova
  o arquivo ou deixe-o fora do índice (o README pode linkar o enunciado no repositório
  original: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).
- **R7. HLD e C4 retratam o HEAD.** Nada que deixou de existir aparece como atual
  (lista em `04-estado-atual-head.md`, seção "Não existe mais").
- **R8. Status só em inglês e do curso:** `Proposed`, `Accepted`, `Rejected`, `Deprecated`,
  `Superseded`. Relações só com os termos `supersedes`, `superseded by`, `amends`,
  `amended by`, `depends on`, `relates to`, sempre com link relativo para a outra ADR.
  A marcação é literalmente `Needs Input` (não traduzir).
- **R9. Datas `AAAA-MM-DD`**, iguais à data de um commit ou rastro **citado na própria ADR**.

## Fluxo de trabalho sugerido

1. **Ler as fontes** na ordem de `01-inventario-de-fontes.md` (comece por `contexto/LEIA-ME.md`).
2. **Conferir o mapa** (`02-mapa-de-decisoes.md`) contra as fontes. O mapa foi montado
   por IA: **cada hash, data e citação precisa ser reconferido** antes de virar ADR.
   Divergências que você achar entre o mapa e as fontes vão para o diário de bordo
   (são candidatas a "erro da IA" no README).
3. **Escrever as ADRs** uma a uma, de 001 a 016, com o modelo de `05-modelos.md`.
   Rode o checklist de evidências (seção A de `06-checklist-validacao.md`) a cada ADR.
4. **Escrever o índice** `docs/adrs/README.md` (tabela + Mermaid + descartados).
   Garanta que as setas do Mermaid batem 1:1 com os metadados.
5. **Escrever o C1** e rodar o `plantuml -checkonly` **imediatamente**. Depois C2 e C3.
6. **Escrever o HLD**, conferindo cada afirmação no código do HEAD e linkando as ADRs
   vigentes (`Accepted`).
7. **Escrever o README** da raiz a partir do diário de bordo.
8. **Validar tudo** com `06-checklist-validacao.md` e só então commitar e dar push.

## Commits

- Mensagens no padrão do repositório (`docs: …`), em português.
- Um commit por entregável é suficiente (ADRs, índice, C4, HLD, README).
- Termine cada mensagem com a linha de coautoria exigida pelo ambiente, se houver.
- `git push origin main` (o remoto `origin` é o fork). Nunca `--force`.
