# Cadastro Nacional da Pessoa Jurídica - CNPJ

Transformação dos dados abertos do Cadastro Nacional da Pessoa Jurídica (CNPJ) utilizando **dbt** e **DuckDB** para padronizar, documentar e consolidar as tabelas disponibilizadas pela Receita Federal do Brasil.

![CNPJ](readme/img/dados_abertos_cnpj.gif)

## Visão geral

Este repositório demonstra um pipeline de dados do CNPJ com foco em reprodutibilidade e baixo custo. Os arquivos oficiais são lidos diretamente em **Parquet** a partir de um armazenamento de blobs (exemplo em Azure), tratados com **dbt** e consolidados em modelos de negócio como a visão de `empresa`.

## Estrutura do projeto

- `dados_abertos_cnpj/dbt_project.yml`: configurações principais do projeto dbt, incluindo schemas por camada (raw/bronze/silver/gold) e extensões DuckDB (`azure`, `parquet`).
- `dados_abertos_cnpj/models/`
  - `sources/`: mapeamento das tabelas externas em Parquet via `__source.yml` e views de leitura (`src_*.sql`).
  - `staging/`: limpeza e tipagem das colunas originais (`stg_*.sql` e `.yml`).
  - `intermediate/`: modelos auxiliares, como a expansão das CNAEs secundárias (`int_cnae_secundaria.sql`).
  - `marts/`: modelos finais para consumo, destacando `empresa.sql` e `cnae_secundaria.sql`.
- `requirements.txt`: dependências Python para execução local (dbt, DuckDB e Azure Blob Storage).
- `readme/img/`: artefatos visuais utilizados na documentação.

## Pré-requisitos

- Python 3.x instalado.
- Acesso a um armazenamento de blobs (ex.: Azure Blob Storage) com permissão de leitura dos arquivos Parquet.
- DuckDB com extensões `azure` e `parquet` habilitadas (carregadas automaticamente pela configuração do profile dbt abaixo).

## Configuração do ambiente

Crie e ative um ambiente virtual e instale as dependências:

```bash
python -m venv dbt_env
source dbt_env/bin/activate
pip install -r requirements.txt
```

## Download dos dados abertos do CNPJ

1. Acesse o portal [dados abertos - CNPJ](https://dados.gov.br/dados/conjuntos-dados/cadastro-nacional-da-pessoa-juridica---cnpj).
2. Na aba **Recursos**, baixe os arquivos `DADOS ABERTOS CNPJ` desejados. Cada mês está compactado em `.zip` contendo um `.csv`.
3. Extraia todos os CSVs e armazene-os organizados por diretório/ano para facilitar a conversão posterior.

## Convertendo os arquivos CSV para Parquet

Para reduzir espaço e facilitar a leitura pelo DuckDB, converta os CSVs para Parquet antes de enviá-los ao armazenamento de blobs. Exemplo em Python:

```python
import pandas as pd
import pyarrow as pa
import pyarrow.parquet as pq

csv_path = "caminho/arquivo.csv"
df = pd.read_csv(csv_path, header=None, encoding="latin1", sep=";", quotechar='"')

# Converte o DataFrame para Parquet
parquet_path = csv_path.replace('.csv', '.parquet')
pq.write_table(pa.Table.from_pandas(df), parquet_path)
print(f"Arquivo Parquet salvo em: {parquet_path}")
```

Carregue os arquivos `.parquet` em um container (ex.: `cnpj`) para que o DuckDB possa ler via `azure://`. O projeto utiliza curingas para localizar arquivos por padrão de nome (como `*SIMPLES*`).

## Configurando o profile do dbt

No arquivo `~/.dbt/profiles.yml`, crie um profile com as credenciais do blob storage. Substitua `nome_conta_armazenamento` e `chave_acesso` pelos valores da sua conta:

```yaml
dados_abertos_cnpj:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ~/dbt/dados_abertos_cnpj/dbt.duckdb
      schema: cnpj
      extensions:
        - azure
        - parquet
      settings:
        azure_storage_connection_string: "DefaultEndpointsProtocol=https;AccountName=nome_conta_armazenamento;AccountKey=chave_acesso"
```

## Fontes e camadas do dbt

- **Sources**: definidos em `models/sources/__source.yml`, apontando para `read_parquet('azure://cnpj/{name}.parquet')` e para padrões específicos (ex.: `*SIMPLES*`).
- **Staging (bronze)**: aplica padronização de tipos e nomenclatura nas tabelas originais (`stg_*`).
- **Intermediate (silver)**: agrega e normaliza estruturas auxiliares; `int_cnae_secundaria.sql` transforma a coluna de CNAEs secundárias em linhas.
- **Marts (gold)**: modelos finais para análise. `empresa.sql` consolida dados cadastrais com descrições de natureza jurídica, CNAE principal, município e situação cadastral, enquanto `cnae_secundaria.sql` expõe as CNAEs secundárias normalizadas.

## Executando o projeto

1. Certifique-se de estar na raiz do repositório (`dados_abertos_cnpj/`).
2. (Opcional) Valide a conexão e configuração: `dbt debug`.
3. Construa todos os modelos: `dbt build`.

A base DuckDB será criada em `~/dbt/dados_abertos_cnpj/dbt.duckdb`, e as tabelas serão materializadas conforme a camada (views ou tables) configurada em `dbt_project.yml`.

## Próximos passos sugeridos

- Publicar a documentação do dbt (`dbt docs generate && dbt docs serve`) para inspecionar lineage e dados de teste.
- Automatizar o fluxo de ingestão e conversão de CSV para Parquet para novos meses de dados.
- Incluir testes adicionais nas tabelas `marts` para garantir integridade de chaves e consistência de domínios.
