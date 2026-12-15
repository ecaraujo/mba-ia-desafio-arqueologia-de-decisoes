# Diário de bordo (matéria-prima do README da raiz)

O README final precisa mostrar **prompts reais** (≥ 2) e **erros reais da IA** (≥ 2) com a
evidência que os denunciou. Não reconstrua isso de memória no fim: registre aqui enquanto
trabalha. Não invente entradas.

## Ferramentas

| Ferramenta | Para quê | Quando |
|------------|----------|--------|
| Claude Code (VS Code) | leitura do enunciado e das fontes, inventário, mapa de decisões e este pacote de trabalho (`docs/adrs/_trabalho/`) | 2026-12-13 |
| … | … | … |

## Ordem do trabalho

1. 2026-12-13: leitura do enunciado; varredura do `git log` completo, dos rastros e do código do HEAD; produção do pacote `docs/adrs/_trabalho/` (inventário, mapa das 16 ADRs, descartados, fatos do HEAD, modelos, checklist).
2. 2026-12-14: avaliação do repositório contra os critérios (sem entrega ainda); reconferência de afirmações do pacote; correção da tabela "Não existe mais".
3. 2026-12-14: escrita das ADR-001 a ADR-016, do índice, do C4, do HLD e do README da raiz; validação com os comandos de `06-checklist-validacao.md`. O registro final dos prompts e dos erros da IA está no `README.md` da raiz.

## Prompts

### P1. Planejamento a partir do enunciado (usado para gerar este pacote)

```text
faça a leitura do arquivo @docs/enunciado.md e gere toda a documentação necessária para
que o agente desenvolvedor por implementar o que foi solicitado.
```

### P2. (modelo) Escrita de uma ADR com conferência de evidência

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

### P3. (modelo) Auditoria cruzada

```text
Para cada afirmação de motivo nas ADRs docs/adrs/ADR-*.md, mostre a citação literal da
fonte que a sustenta. Se não houver citação literal, marque como SEM FONTE.
```

(Substitua P2/P3 pelos prompts que você realmente usar, com os ajustes feitos.)

## Erros da IA percebidos

Formato: **o que a IA afirmou → evidência que contradiz → correção**.

Pontos onde vale vigiar (ver "Armadilhas conhecidas" em `01-inventario-de-fontes.md`):
motivo da unificação (economia × deploy), `docs/ARQUITETURA.md` tratado como atual, header
`X-Clinica`, canal de e-mail, motivo da AWS, POC do Meilisearch como ADR, hashes inventados.

Registrados durante a produção deste pacote:

1. **Contagem de arestas do grafo.** O rascunho do mapa dizia "exatamente estas 11" arestas
   para o Mermaid e listava 12; e declarava `relates to 015` na ADR-014 e `depends on 014` na
   ADR-015, o que viraria duas setas para o mesmo par. **Evidência:** a própria lista no
   `02-mapa-de-decisoes.md`. **Correção:** 12 arestas; relações não simétricas declaradas só
   na origem.
2. Demais erros (commit errado na tabela "Não existe mais", opinião na ADR-012, consequência
   inferida na ADR-013, risco já tratado no HLD R11, relação ambígua nos metadados): ver a
   seção "Erros da IA que foram pegos" do `README.md` da raiz.
