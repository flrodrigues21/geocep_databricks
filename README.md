# GeoCEP | Padronização e enriquecimento de endereços

GeoCEP é um projeto de engenharia de dados em **Databricks, Python, SQL e Delta Lake**. Recebe um CEP e um número de imóvel, combina dados do [ViaCEP](https://viacep.com.br/) e da [BrasilAPI CEP v2](https://brasilapi.com.br/docs#tag/CEP-V2) e disponibiliza o endereço padronizado para consulta.

## Arquitetura medalhão

As quatro camadas ficam em **schemas separados** no catálogo `geocep`.

| Camada | Tabela Delta | O que guarda |
| --- | --- | --- |
| Raw | `geocep.raw.raw_api_tentativas` | Uma linha por tentativa HTTP, com provedor, horário, status e corpo recebido quando disponível. |
| Bronze | `geocep.bronze.bronze_cep_api` | Último retorno válido por CEP, provedor e ambiente. Uma falha não sobrescreve o retorno válido anterior. |
| Silver | `geocep.silver.silver_cep_consolidado` | Uma referência por CEP, com campos normalizados, coordenadas quando válidas e indicador de divergência entre fontes. |
| Gold | `geocep.gold.gold_dim_endereco` | Endereços enriquecidos. A consulta avulsa usa uma chave determinística por CEP e número, separada dos registros que têm ID de origem. |

Na Silver, o ViaCEP tem prioridade nos campos de endereço. A BrasilAPI preenche campos vazios e fornece as coordenadas quando válidas. O CEP é armazenado como texto para preservar zeros à esquerda. O número é informado na entrada; as APIs não verificam se o imóvel existe.

### Fluxo da consulta

1. `Notebooks/Fcn_Logradouro` busca **CEP + número** na Gold. Se encontra uma linha com referência válida, retorna dali (`GOLD_HIT`), sem acionar a coleta.
2. Em caso de `GOLD_MISS`, chama `Api_Geocep`. Os dois extratores verificam o cache da Bronze por provedor. Para uma referência dos últimos seis meses, reutilizam o cache; senão, consultam a API e registram cada tentativa na Raw.
3. `Api_Geocep` atualiza Bronze e Silver. O notebook de consulta enriquece o endereço com a Silver, grava na Gold via `MERGE` e lê o resultado da Gold. Para consulta avulsa, usa `sistema_origem = 'CONSULTA_AVULSA'`.
4. Se não houver referência utilizável na Silver, retorna `SEM_REFERENCIA_CEP` sem gravar na Gold. Esse retorno também pode ocorrer por indisponibilidade das APIs; consulte a Raw antes de concluir que o CEP não existe.

As chamadas têm timeout e até três tentativas em falhas de rede, HTTP 429 ou HTTP 5xx, com intervalo entre chamadas e espera progressiva nas novas tentativas. O cache de seis meses vale para a **Bronze**; um acerto na **Gold** não tem expiração automática nesta versão.

## Estrutura

```text
Config/
  Raw.dbquery.ipynb             # Schema e tabela da Raw
  Bronze.dbquery.ipynb          # Schema e tabela da Bronze
  Silver.dbquery.ipynb          # Schema e tabela da Silver
  Gold.dbquery.ipynb            # Schema e tabela da Gold
src/
  01_api_viaCep.ipynb           # Consulta ViaCEP e registra tentativas
  02_api_brasilapi.ipynb        # Consulta BrasilAPI e registra tentativas
Api_Geocep.ipynb               # Chama os extratores e atualiza Bronze e Silver
Notebooks/
  Exemplo Uso.ipynb             # Uma chamada ao fluxo e quatro consultas de inspeção
  Fcn_Logradouro.ipynb          # Consulta Gold, carga em caso de miss e exportação opcional
  Export_Output_Example.ipynb   # Exemplo legado de cópia de Parquet
DQ/
  DQ_CEP.ipynb                 # Auditoria das quatro camadas e exportação JSON
Requirements.txt               # Arquivo de dependências mantido no repositório
```

Os DDLs legados de `Config/` que apontam para `geocep.default` não são necessários para executar o fluxo medalhão.

## Preparação

1. Abra o repositório como uma pasta Git no Databricks. Use compute com Python/Spark e acesso ao Unity Catalog.
2. Garanta que o catálogo `geocep` exista e que você possa criar schemas e tabelas nele. Execute os DDLs de **Raw, Bronze, Silver e Gold** em `Config/`. Na Gold, execute só o `CREATE SCHEMA` e o `CREATE TABLE`; a consulta de contagem no fim do notebook é um diagnóstico da migração e depende das tabelas antigas na `default`.
3. Para consultas sem cache, o compute precisa de acesso HTTPS aos dois provedores. As APIs não exigem chave. Os extratores atuais usam `urllib`, da biblioteca padrão do Python; `spark`, PySpark e `dbutils` vêm do runtime do Databricks.
4. Se for exportar Parquet ou JSON, tenha o Volume gerenciado `geocep.default.geocep` com permissão de escrita. O Volume guarda arquivos; as tabelas Delta ficam nos quatro schemas acima.

## Como executar

Abra **`Notebooks/Exemplo Uso.ipynb`**, preencha o widget `cep` (com ou sem hífen) e execute **Run all**. A primeira célula faz uma chamada a `Fcn_Logradouro` com o número `123` e mostra o JSON de retorno. As quatro células seguintes consultam **Raw, Bronze, Silver e Gold** pelo mesmo CEP do widget.

Para validar em um ambiente vazio:

1. Faça a primeira consulta. Se ao menos um provedor devolver referência utilizável, haverá uma referência na Silver e um endereço na Gold para a combinação consultada. A Raw mostra as tentativas feitas e a Bronze mostra os sucessos por fonte.
2. Rode novamente com **o mesmo CEP e número**. O resultado deve vir da Gold, sem novas tentativas na Raw e sem duplicar a linha da Gold.
3. Para consultar outro número, execute **`Notebooks/Fcn_Logradouro.ipynb`** diretamente com os widgets `cep` e `numero`. Um número diferente é outro endereço na Gold, mesmo quando usa a mesma referência na Silver.

## Qualidade e exportações

- **Data Quality:** execute `DQ/DQ_CEP.ipynb` para atualizar `geocep.gold.dq_cep_medalhao` e exportar `/Volumes/geocep/default/geocep/quality/relatorio_dq.json`. A auditoria verifica volume, alertas e chaves inconsistentes por camada. Na Raw, várias tentativas para o mesmo CEP são esperadas; o identificador da tentativa é que deve ser único.
- **Parquet:** na execução direta de `Notebooks/Fcn_Logradouro`, com `retornar_json=false`, a célula de exportação grava o resultado da Gold em `/Volumes/geocep/default/geocep/output/historico_gold`, em modo append, com Snappy e partições por ano e mês. A execução do `Exemplo Uso` pede JSON e encerra antes dessa exportação. O Parquet não alimenta as tabelas Delta.
- A amostra já versionada em `output/` e o notebook `Export_Output_Example` são do fluxo anterior. A saída atual da Gold fica no Volume indicado acima.