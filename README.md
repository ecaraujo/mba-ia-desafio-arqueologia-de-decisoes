# Horalis — arqueologia de decisões

Este repositório é um fork do desafio [Arqueologia de Decisões](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) (o enunciado original está no README do repositório base). Ele traz a reconstrução das decisões arquiteturais da Horalis (2019–2025) e o retrato da arquitetura atual, feitos a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`.

Este README conta como o trabalho foi conduzido com IA.

## Como navegar a entrega

| Ordem | Onde | O que é |
|-------|------|---------|
| 1 | [`docs/adrs/README.md`](docs/adrs/README.md) | Porta de entrada das decisões: tabela das 16 ADRs, linha do tempo, grafo de relações e os 15 candidatos que não viraram ADR, com a regra dos 3 Es |
| 2 | [`docs/adrs/ADR-001…ADR-016`](docs/adrs/) | As ADRs, em MADR, com status, data, relações, evidências, Needs Input e divergências |
| 3 | [`docs/HLD.md`](docs/HLD.md) | O sistema como está no HEAD: componentes, fluxos, dados, interfaces, escalabilidade, segurança, observabilidade e riscos |
| 4 | [`docs/c4/`](docs/c4/) | C4 em PlantUML: [`horalis-c1.puml`](docs/c4/horalis-c1.puml) (contexto), [`horalis-c2.puml`](docs/c4/horalis-c2.puml) (containers), [`horalis-c3.puml`](docs/c4/horalis-c3.puml) (componentes da aplicação) |
| 5 | [`docs/adrs/_trabalho/`](docs/adrs/_trabalho/00-LEIA-PRIMEIRO.md) | Artefatos intermediários: inventário de fontes, mapa de decisões, candidatos descartados, fatos do HEAD, modelos, checklist de validação e diário de bordo. **Não são ADRs** |

Sugestão de leitura: comece pelo índice das ADRs (1). Para ver o porquê dos dois momentos centrais da história, leia as [ADR-003](docs/adrs/ADR-003-isolamento-por-schema-por-clinica.md) e [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id.md) (multi-tenancy) e as [ADR-005](docs/adrs/ADR-005-lembretes-sincronos-por-comando-agendado.md) a [ADR-008](docs/adrs/ADR-008-sms-via-twilio-para-lembretes.md) e [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-com-fallback-para-sms.md) (lembretes). Depois leia o HLD (3) com os diagramas C4 (4) abertos ao lado.

Nada fora de `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e deste README foi alterado. O histórico do repositório base está intacto e os commits desta entrega estão por cima dele.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (extensão do VS Code, modelo Claude Opus 5.5) | Agente único do trabalho, com acesso ao terminal. Usos: <ul><li>ler o enunciado, as fontes e o histórico completo do git (`git log`, `git show --stat`, `git show <hash>:<arquivo>`);</li><li>montar o pacote de planejamento em `docs/adrs/_trabalho/`;</li><li>escrever as ADRs, o índice, o HLD, os diagramas e este README;</li><li>rodar os scripts de verificação dos critérios de aceite.</li></ul> |
| Git e Git Bash | Fonte primária de fatos (datas, arquivos, autores) e verificação de evidências: `git cat-file -e`, `git log main -- <caminho>`, `git merge-base --is-ancestor`, `git diff --stat` |
| Java + PlantUML | Compilação dos diagramas C4 com `-checkonly` (ver "Validação") |

Os plugins de ADR e C4 do marketplace do curso não foram usados. O formato exigido aqui (status em inglês, `Needs Input` literal, datas `AAAA-MM-DD`, citação de commits) foi escrito direto num modelo próprio ([`_trabalho/05-modelos.md`](docs/adrs/_trabalho/05-modelos.md)). O C4 partiu dos fatos do HEAD levantados em [`_trabalho/04-estado-atual-head.md`](docs/adrs/_trabalho/04-estado-atual-head.md), no lugar do FDD que o plugin espera.

## Como o trabalho foi organizado

O trabalho foi feito em três rodadas, cada uma disparada por um prompt curto (abaixo). A ordem foi: **planejar, avaliar o plano contra a entrega, executar e validar**.

1. **Leitura e inventário (rodada 1).** O agente leu as fontes nesta ordem:
   1. o enunciado;
   2. o `git log` completo (163 commits, 2019-04-01 a 2026-11-26), com os arquivos de cada commit importante;
   3. os rastros, começando pelo `contexto/LEIA-ME.md`, depois as atas, o e-mail, o postmortem, os dois canais do Slack e o `docs/ARQUITETURA.md`;
   4. o código do HEAD: compose, Dockerfile, rotas, middleware, tenancy, lembretes, models e migrations.

   O resultado virou o pacote [`docs/adrs/_trabalho/`](docs/adrs/_trabalho/00-LEIA-PRIMEIRO.md):
   - o inventário das fontes, com o peso e as armadilhas de cada uma;
   - o mapa das 16 decisões, com data, status, relações, evidências, Needs Input e divergências;
   - os candidatos descartados;
   - os fatos do HEAD e a lista do que não existe mais;
   - os modelos e o checklist dos critérios de aceite em forma de comandos.
2. **Avaliação (rodada 2).** O agente comparou o repositório com os critérios de aceite e constatou que ainda não havia entrega, só o planejamento. Reconferiu no código e no git afirmações do pacote que ainda não tinham sido checadas (status de agendamento, rota `/health`, comandos removidos) e corrigiu uma delas (erro 2 abaixo).
3. **Execução (rodada 3).**
   1. ADRs de 001 a 016, em ordem cronológica, cada uma escrita a partir da entrada do mapa e das fontes originais, não do mapa sozinho;
   2. verificação automática de nomes, datas, status, seções, hashes e caminhos;
   3. extração das relações declaradas nos metadados para montar o grafo do índice;
   4. o índice;
   5. os três níveis do C4;
   6. o HLD, com uma segunda leitura do código para cada fluxo e risco;
   7. este README;
   8. a validação final das restrições do repositório.

## Prompts

Os três prompts que conduziram o trabalho, escritos pelo autor, na íntegra:

```text
faça a leitura do arquivo @docs/enunciado.md e gere toda a documentação necessária para
que o agente desenvolvedor por implementar o que foi solicitado.
```

```text
revise o projeto e avalie a entrega
```

```text
prossiga
```

O primeiro prompt deixou de propósito para o agente a tarefa de transformar o enunciado num plano executável e verificável. O segundo prompt funcionou como checagem do plano contra os critérios. A instrução de trabalho que de fato guiou a escrita de cada ADR ficou no pacote de planejamento ([`_trabalho/07-diario-de-bordo.md`](docs/adrs/_trabalho/07-diario-de-bordo.md)), adaptada a partir das regras do enunciado:

```text
Escreva docs/adrs/ADR-0NN-<slug>.md seguindo docs/adrs/_trabalho/05-modelos.md e a entrada
ADR-0NN de docs/adrs/_trabalho/02-mapa-de-decisoes.md. Regras:
- todo motivo, alternativa e consequência precisa citar o rastro (arquivo + data) ou o commit;
- o que as fontes não respondem vira "Needs Input: <o que falta saber>";
- antes de escrever cada hash, rode git cat-file -e <hash> e git log -1 --format='%ad %s' --date=short <hash>;
- antes de citar um caminho, rode git log main --oneline -- <caminho>;
- não opine; riscos vão para o HLD.
No fim, liste cada afirmação de "porquê" da ADR com a fonte de onde saiu.
```

E a pergunta usada em cada ADR com Needs Input, que vem da dica do enunciado: *"de onde saiu esse porquê? Se a resposta for um palpite, é Needs Input."* Foi ela que manteve sem motivo inventado:
- a escolha do Postgres ([ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md));
- a escolha da VPS ([ADR-004](docs/adrs/ADR-004-hospedagem-em-vps-unica.md));
- a ida para a AWS ([ADR-011](docs/adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)), mesmo havendo problemas da VPS registrados em 2020 que "explicariam" a migração.

## Erros da IA que foram pegos

Todos aconteceram nesta entrega e foram corrigidos antes do commit.

1. **Grafo de relações com contagem errada e seta duplicada.**
   - **O que a IA escreveu:** no mapa de decisões, "exatamente estas 11" arestas para o Mermaid, seguidas de uma lista com 12. Além disso, a ADR-014 declarava `relates to 015` e a ADR-015 `depends on 014`, o que daria duas setas para o mesmo par.
   - **Evidência:** a própria lista, contada linha a linha, e o critério "uma seta por par".
   - **Correção:** 12 arestas; relações não simétricas (`depends on`, `relates to`) declaradas só na ADR de origem.
2. **Commit errado para a remoção dos comandos de tenancy.**
   - **O que a IA escreveu:** a tabela "Não existe mais" atribuía `tenants:migrate`, `tenants:criar` e os comandos de cópia de dados a "`827b1b7`, `d7a7363` (confira)".
   - **Evidência:** `git show --stat d7a7363` mostra que esse commit removeu `UnificarSchemas.php` e `MigrarAnexosParaS3.php`; `TenantsMigrate.php` e `CriarTenant.php` saíram em `827b1b7`.
   - **Correção:** duas linhas separadas, cada uma com o commit certo.
3. **Opinião disfarçada de consequência na ADR-012.**
   - **O que a IA escreveu:** a primeira versão listava como consequência negativa que "o download passa a sair do controle da aplicação durante a validade da URL".
   - **Evidência:** nenhuma fonte diz isso; é uma análise da IA sobre o código, e o enunciado proíbe opinião nas ADRs.
   - **Correção:** a frase saiu da ADR e virou o risco R5 do HLD.
4. **Consequência inferida na ADR-013.**
   - **O que a IA escreveu:** "uma indisponibilidade [do Redis] afeta o painel, não só os lembretes", como consequência da decisão de 2021.
   - **Evidência:** o Slack de 2021-08-10 e o postmortem só dizem que o Redis guarda "fila e sessões"; ninguém avaliou esse efeito na época.
   - **Correção:** a ADR ficou com o fato citado no postmortem e com um `Needs Input` para as consequências avaliadas; o risco de ponto único foi para o HLD (R9).
5. **Risco que o código já trata.**
   - **O que a IA escreveu:** no rascunho do HLD, que rodar de novo o `pacientes:criptografar` sobre dados já criptografados "precisa ser seguro", sugerindo um problema.
   - **Evidência:** `app/Console/Commands/CriptografarDadosPacientes.php` testa `Crypt::decryptString` e pula o que já está criptografado.
   - **Correção:** o risco R11 descreve o que o código faz.
6. **Relação ambígua nos metadados.**
   - **O que a IA escreveu:** nas ADR-001, 007 e 014, o campo de relações dizia "nenhuma declarada aqui (a ADR-009 depends on esta)".
   - **Evidência:** o script que extrai as relações dos metadados para comparar com o Mermaid mostrou que um leitor (ou avaliador) poderia tomar esse texto como uma relação declarada, inclusive no sentido inverso.
   - **Correção:** o campo passou a dizer só "nenhuma".

Também houve armadilhas em que a IA **não** caiu porque o plano as listava antes da escrita ([`_trabalho/01-inventario-de-fontes.md`](docs/adrs/_trabalho/01-inventario-de-fontes.md), "Armadilhas conhecidas"):
- tomar "economia de RDS" (Slack de 2023) como motivo da unificação, contra a ata de 2022;
- tratar o `docs/ARQUITETURA.md` ou o header `X-Clinica` de 2021 como estado atual;
- registrar a prova de conceito do Meilisearch como ADR `Rejected`.

## Validação

Os critérios de aceite foram convertidos em comandos ([`_trabalho/06-checklist-validacao.md`](docs/adrs/_trabalho/06-checklist-validacao.md)). Resultado nesta entrega:
- 16 ADRs numeradas de 001 a 016, sem buracos, com datas em ordem;
- status e seções presentes em todas;
- todos os hashes citados existem (`git cat-file -e`);
- todos os caminhos citados existem no HEAD ou no histórico da `main`;
- as setas do Mermaid batem uma a uma com as 12 relações dos metadados;
- o último commit do base (`683762f`) é ancestral da `main`;
- `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` sai vazio.

Compilação do C4: `plantuml -checkonly` termina com código 0 (detalhes abaixo).

### Compilação do C4

Os três arquivos usam a biblioteca C4 padrão do PlantUML (`!include <C4/...>`). Foram compilados com o `plantuml.jar` oficial (versão 1.2026.10), baixado fora do repositório, usando o mesmo comando do avaliador:

```bash
java -jar plantuml.jar -checkonly "docs/c4/*.puml"; echo $?   # 0
```

Os PNG gerados foram conferidos visualmente e não fazem parte da entrega. O download do jar chegou a ser bloqueado pela política de permissões do ambiente e só foi feito depois da autorização explícita do autor.
