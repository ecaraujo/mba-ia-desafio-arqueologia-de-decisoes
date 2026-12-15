# Checklist de validação (critérios de aceite → comandos)

Rode tudo no Git Bash, na raiz do repositório. `BASE=683762f` é o último commit do repositório base.

## A. ADRs

```bash
# A1. Quantidade (8 a 16), nomes, numeração contínua a partir de 001
ls docs/adrs/ | grep -E '^ADR-[0-9]{3}-[a-z0-9]+(-[a-z0-9]+)*\.md$'
ls docs/adrs/ADR-*.md | wc -l
ls docs/adrs/ADR-*.md | sed -E 's#.*/ADR-([0-9]{3}).*#\1#' | awk '{ if ($1+0 != NR) print "buraco/ordem em", $1 }'

# A2. Datas em ordem não decrescente
for f in docs/adrs/ADR-*.md; do grep -m1 -oE '[0-9]{4}-[0-9]{2}-[0-9]{2}' "$f"; done | sort -c && echo "datas em ordem"

# A3. Status válido e seções presentes
for f in docs/adrs/ADR-*.md; do
  grep -qE '\*\*Status:\*\* (Proposed|Accepted|Rejected|Deprecated|Superseded)' "$f" || echo "STATUS? $f"
  for s in 'Contexto' 'Opções consideradas' 'Decisão' 'Positivas' 'Negativas' 'Evidências'; do
    grep -q "## .*$s\|### .*$s" "$f" || echo "SEÇÃO '$s'? $f"
  done
done

# A4. Todo hash citado existe
grep -ohE '`[0-9a-f]{7,40}`' docs/adrs/ADR-*.md | tr -d '`' | sort -u | while read h; do
  git cat-file -e "$h^{commit}" 2>/dev/null || echo "HASH INEXISTENTE: $h"
done

# A5. Todo caminho citado existe no HEAD ou no histórico da main
grep -ohE '`[A-Za-z0-9_./-]+\.(php|md|yml|json|sql|sh|conf|ini|xml|css)`' docs/adrs/ADR-*.md docs/HLD.md | tr -d '`' | sort -u | while read p; do
  [ -n "$(git log main --oneline -- "$p" | head -1)" ] || echo "CAMINHO SEM HISTÓRICO: $p"
done
# (caminhos de pasta, como app/Tenancy/, confira à parte com git log main --oneline -- <pasta>)

# A6. Cada ADR tem ao menos um hash e um caminho
for f in docs/adrs/ADR-*.md; do
  grep -qE '`[0-9a-f]{7,40}`' "$f" || echo "SEM HASH: $f"
  grep -qE '`[A-Za-z0-9_./-]+\.[a-z]+`' "$f" || echo "SEM CAMINHO: $f"
done

# A7. A data de cada ADR coincide com um commit ou rastro citado nela
#     (manual: para cada ADR, compare a Data com git log -1 --format=%ad --date=short <hash citado>
#      ou com a data do rastro citado)
```

- [ ] Pares de substituição/emenda declarados nas duas ADRs, com link; a substituída está `Superseded`.
- [ ] Needs Input onde a fonte não responde (mínimo: ADR-002, ADR-004, ADR-011).
- [ ] Divergência registrada e fonte adotada justificada (ADR-015).
- [ ] Nenhuma ADR sobre item da lista de descartados (POC Meilisearch, Pint, tuning, upgrades, bugfix…).
- [ ] Nenhuma opinião sua nas ADRs; riscos foram para o HLD.
- [ ] Links relativos entre ADRs funcionam (`[ADR-003](ADR-003-....md)`).

## B. Índice `docs/adrs/README.md`

- [ ] Tabela com todas as ADRs: número, título, status, data, link.
- [ ] Linha do tempo.
- [ ] Mermaid renderiza no GitHub (confira após o push).
- [ ] Setas do Mermaid = relações dos metadados (uma por par, nenhuma a mais):

```bash
grep -ohE '(supersedes|superseded by|amends|amended by|depends on|relates to) \[ADR-[0-9]{3}' docs/adrs/ADR-*.md | sort | uniq -c
grep -E -- '-- *(supersedes|amends|depends on|relates to) *-->' docs/adrs/README.md
```

- [ ] ≥ 4 candidatos descartados, cada um com evidência e qual dos 3 Es falha.

## C. HLD

- [ ] Seções: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade, riscos.
- [ ] Nada da tabela "Não existe mais" (`04-estado-atual-head.md`) aparece como atual:

```bash
grep -niE 'search_path|tenants:migrate|tenants:criar|DefinirSchemaTenant|X-Clinica|lembretes:enviar|mailhog|meilisearch|scout|deploy\.sh|storage/app/anexos|EmailCanal|VPS' docs/HLD.md docs/c4/*.puml
# cada ocorrência precisa estar explicitamente em contexto histórico (ou não existir)
```

- [ ] Todos os containers do `docker-compose.yml` aparecem: nginx, app, worker, scheduler, postgres, redis, s3.
- [ ] Links para ADRs `Accepted` funcionam.

## D. C4

```bash
# Java é necessário. Baixe o jar oficial (fora do repositório, ex. no scratchpad):
# https://github.com/plantuml/plantuml/releases  → plantuml-<versão>.jar
java -version
java -jar /caminho/plantuml.jar -checkonly "docs/c4/*.puml"; echo "exit=$?"   # precisa ser 0
grep -l '!include <C4/' docs/c4/*.puml
```

- [ ] Três arquivos, nível no nome (`horalis-c1.puml`, `-c2`, `-c3`).
- [ ] C2: toda `Rel(...)` tem tecnologia/protocolo (4º argumento):

```bash
grep -nE '^\s*Rel(_[A-Za-z]+)?\(' docs/c4/horalis-c2.puml | awk -F',' 'NF<4 {print "SEM TECNOLOGIA:", $0}'
```

- [ ] Nada que deixou de existir aparece nos três níveis.
- [ ] O `plantuml.jar` fica **fora** do repositório (no scratchpad ou em outra pasta). Não commite o jar nem os PNG/SVG gerados.

## E. README da raiz

- [ ] Ferramentas de IA usadas e o papel de cada uma.
- [ ] Ordem da investigação e da produção de cada parte.
- [ ] ≥ 2 prompts reais em blocos de código.
- [ ] ≥ 2 erros concretos da IA: o que ela disse, a evidência que denunciou, a correção.
- [ ] Mapa da entrega e ordem sugerida de leitura; link para o enunciado original.

## F. Restrições (rode por último, depois do commit)

```bash
BASE=683762f
git merge-base --is-ancestor $BASE main; echo "ancestral exit=$?"          # 0
git diff --stat $BASE main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'   # vazio
git status --short   # docs/enunciado.md NÃO pode estar commitado
git log --oneline $BASE..main   # só os seus commits, por cima do base
```
