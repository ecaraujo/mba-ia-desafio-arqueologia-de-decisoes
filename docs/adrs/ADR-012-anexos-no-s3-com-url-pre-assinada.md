# ADR-012: Anexos no Amazon S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
- **Origem da data:** `contexto/slack/arquitetura.md`, 2021-08-10 11:05; commit `72295a3` no mesmo dia

## Contexto e problema

Com a segunda instância da aplicação atrás do balanceador, uma clínica relatou que "o anexo sumiu": o exame enviado de manhã dava 404, de forma intermitente (`contexto/slack/arquitetura.md`, 2021-08-10 10:40 a 10:42). Os anexos ficavam no disco local do servidor, em `storage/app/anexos`; "upload caiu numa instância e o download na outra" (Juliana, 10:45). A segunda instância foi retirada até a solução (10:50 a 10:51).

## Fatores de decisão

- Rodar com mais de uma instância da aplicação (2021-08-10 09:12, 10:50).
- O arquivo de exame não pode ficar público: "o arquivo nunca fica público" (Rafael, 11:05).

## Opções consideradas

1. Anexos no Amazon S3, com download por URL pré-assinada de curta validade.

**Needs Input:** as fontes não registram alternativas avaliadas (por exemplo, disco compartilhado entre instâncias ou afinidade de sessão no balanceador). A decisão aparece em cerca de 25 minutos de conversa, já com a solução.

## Decisão

Opção escolhida: **anexos no S3, download por URL pré-assinada (`temporaryUrl`) "expirando em poucos minutos"** (Rafael, 11:05). O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role só com put/get nele (Thiago, 11:08). Um comando copiou os arquivos existentes e atualizou os caminhos no banco (11:12; 2021-08-12 11:40). Em desenvolvimento, um serviço S3 local no compose (11:12; `72295a3`).

No HEAD, `app/Anexos/ArmazenamentoAnexos.php` grava em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` no disco `s3` e gera URLs válidas por 10 minutos (`VALIDADE_MINUTOS = 10`); `GET /anexos/{id}` redireciona para essa URL.

## Consequências

### Positivas

- Cerca de 41 mil anexos copiados e as duas instâncias de volta ao balanceador; upload e download testados alternando instância (`contexto/slack/arquitetura.md`, 2021-08-18 08:50 a 10:02).
- Os arquivos locais foram apagados após a conferência das contagens (2021-08-19 11:40).

### Negativas

- Dependência de um serviço da AWS para um fluxo do painel; em desenvolvimento é preciso um S3 local (`docker-compose.yml`, serviço `s3`).
- Ajustes posteriores: content-type dos anexos (`6ac7756`), criação do bucket na subida do S3 local (`23ac85a`).

## Evidências

- Commits: `72295a3` (2021-08-10, disco s3 e serviço s3 local no compose), `1eec607` (2021-08-11, anexos no s3 com url temporária), `220dd2e` (2021-08-12, comando para migrar anexos locais para o s3), `6ac7756` (2021-08-24, content-type dos anexos), `e1f518b` (2021-09-14, anexos com storage fake), `d7a7363` (2022-08-09, remove comandos de migração já executados).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`, `app/Console/Commands/MigrarAnexosParaS3.php` (no histórico).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` ("Anexos", estado anterior).
