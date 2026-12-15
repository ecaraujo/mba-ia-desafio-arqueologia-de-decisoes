# ADR-014: Criptografia em nível de campo de CPF e notas clínicas, com hash com chave para a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:** nenhuma
- **Origem da data:** resposta de Rafael Lima em 2022-05-04 09:15, na thread `contexto/emails/2022-05-03-dpo-criptografia.md`

## Contexto e problema

Depois do incidente de 2022-04-12, a equipe avaliava deixar de separar cada clínica no seu schema e guardar os dados de todas juntos (`contexto/emails/2022-05-03-dpo-criptografia.md`; ver [ADR-015](ADR-015-schema-unico-com-tenant-id.md)). Consultada, a DPO respondeu em 2022-05-03 que isso "não é proibido, mas muda o nível de proteção que hoje vem 'de graça' pela separação".

## Fatores de decisão

- Notas clínicas são dado de saúde, portanto sensível; CPF também precisa de proteção (DPO, item 1).
- Com os dados juntos, "uma consulta mal escrita que traga registros de outra clínica" mostraria dados em texto claro (DPO, item 2).
- "A recepção busca paciente por CPF o tempo todo" (DPO, item 3).
- A chave do hash deve ficar separada do banco (DPO, item 3).

## Opções consideradas

1. Confiar na criptografia em repouso do banco gerenciado, já ativada na AWS.
2. Criptografar `cpf` e `notas_clinicas` campo a campo na aplicação, com um hash com chave do CPF para a busca.

## Decisão

Opção escolhida: **criptografia campo a campo na aplicação e hash com chave do CPF** — "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu" (Rafael, 2022-05-04 09:15). A opção 1 foi descartada pela DPO: a criptografia de disco "protege contra outro tipo de risco (alguém levar o disco ou um backup). Não protege contra acesso pela aplicação nem contra consultas" (item 2).

A ata de 2022-05-20 detalha a implementação: cast `encrypted` do Laravel em `cpf` e `notas_clinicas`, coluna `cpf_hash` com HMAC-SHA256 e chave própria, e conversão dos dados existentes em todos os schemas, "em produção desde 17/05" (`contexto/atas/2022-05-20-reuniao-tenancy.md`, "Condição para a migração"). Commits: `1be1d22`, `98ff77d`, `1896d92`.

## Consequências

### Positivas

- Quem olha a tabela diretamente vê "apenas um texto embaralhado" (DPO, item 1).
- A busca por CPF continua funcionando, por comparação do hash (`98ff77d`; `app/Http/Controllers/PacienteController.php`).
- Passou a ser a condição para iniciar a unificação do banco (ata 2022-05-20; [ADR-015](ADR-015-schema-unico-com-tenant-id.md)).

### Negativas

- O CPF deixou de ser pesquisável diretamente; a busca exige o CPF completo para gerar o mesmo hash (DPO, item 3).
- Uma chave a mais para guardar fora do banco (`CPF_HASH_KEY`, `98ff77d`), além da chave de criptografia da aplicação (DPO, item 3).
- Os dados existentes precisaram de um comando de conversão em todos os schemas (`1896d92`; ata 2022-05-20).

## Evidências

- Commits: `1be1d22` (2022-05-10, criptografia de cpf e notas clínicas), `98ff77d` (2022-05-12, busca de paciente por cpf com hash), `1896d92` (2022-05-17, comando para criptografar dados existentes), `0b019de` (2022-05-24, testes de criptografia e busca por cpf).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (2022-05-03 e 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md`.
