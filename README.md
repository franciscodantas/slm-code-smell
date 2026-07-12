# SLM Code Smell

Este repositório reúne dados, notebooks e resultados de experimentos para detecção de *code smells* em código Java usando modelos de linguagem locais via Ollama. O projeto trabalha principalmente com dois conjuntos de dados:

- **MLCQ**: base anotada com exemplos de `Blob`, `Data Class`, `Feature Envy` e `Long Method`, separados por severidade.
- **Original Work**: base própria com exemplos de `Conditional Logic`, `Exception Handling` e `Magic Number`.

O fluxo principal é:

1. Preparar amostras de código a partir dos dados brutos.
2. Executar detecção de code smells com um ou dois agentes.
3. Salvar as respostas dos modelos em CSV e TXT para análise posterior.

## Estrutura do Repositório

```text
.
├── dados/
│   ├── code-smell-definition/
│   │   ├── code_smell_definitions_and_refactorings.txt
│   │   └── code_smell_definitions_and_refactorings_original.txt
│   ├── raw/
│   │   ├── mlcq-db/
│   │   │   └── MLCQCodeSmellSamples.csv
│   │   └── original-work/
│   │       ├── Dataset.csv
│   │       ├── Conditional-Logic/
│   │       ├── Exception-Handling/
│   │       └── Magic-Number/
│   └── processed/
│       └── mlcq-db/
├── notebooks/
│   ├── data_processing.ipynb
│   ├── code_smell_detect_single_agent.ipynb
│   └── code_smell_detect_double_agent.ipynb
└── resultados/
    ├── mlcq/
    └── original-work/
```

## Pastas Principais

### `dados/code-smell-definition`

Contém os textos usados nos prompts para definir cada code smell e sugerir refatorações.

O arquivo `code_smell_definitions_and_refactorings.txt` segue este formato:

```python
code_smell_name = "Blob"
code_smell_definition = """
The Blob code smell occurs when...
How to refactor?
...
"""
```

Os notebooks de detecção usam esse padrão para localizar a definição correta pelo nome do smell.

### `dados/raw`

Contém os datasets originais.

- `dados/raw/mlcq-db/MLCQCodeSmellSamples.csv`: dataset MLCQ bruto, separado por `;`.
- `dados/raw/original-work/Dataset.csv`: dataset consolidado do trabalho original.
- `dados/raw/original-work/<smell>/`: recortes por smell do dataset original.

### `dados/processed`

Contém amostras processadas a partir do MLCQ. A estrutura é:

```text
dados/processed/mlcq-db/<code-smell>/<severity>/<timestamp>.csv
```

Exemplo:

```text
dados/processed/mlcq-db/blob/major/20260710_190151.csv
```

Cada CSV processado contém até 10 exemplos válidos por combinação de smell e severidade. As colunas esperadas são:

- `Id`
- `LLM`
- `Date`
- `Code Smell`
- `Language`
- `Project`
- `URL`
- `Method`
- `Code`
- `Line Count`

### `notebooks`

Contém os notebooks que executam o pipeline.

- `data_processing.ipynb`: lê o MLCQ bruto, baixa os arquivos do GitHub, extrai os trechos anotados e gera CSVs processados.
- `code_smell_detect_single_agent.ipynb`: executa a detecção usando um único agente LLM.
- `code_smell_detect_double_agent.ipynb`: executa a detecção com dois agentes: um detector e um avaliador.

### `resultados`

Contém as saídas já geradas pelos experimentos.

- `resultados/mlcq/<modelo>/<smell>/<severity>/`: resultados sobre o MLCQ processado.
- `resultados/original-work/<smell>/<modelo>/`: resultados sobre o dataset original.

Normalmente cada execução gera:

- um CSV com as respostas do modelo;
- um arquivo `agentes.txt` com o log textual completo da execução.

## Pré-requisitos

Os notebooks foram pensados para execução no Google Colab com Google Drive montado. Eles instalam as dependências durante a execução.

Dependências principais:

- Python 3
- pandas
- requests
- tqdm
- ipywidgets
- langchain
- langchain-community
- langchain-core
- langchain-ollama
- Ollama

Nos notebooks de detecção, o próprio Colab executa comandos para:

```bash
sudo apt-get update -qq
sudo apt-get install -y -qq pciutils zstd curl
pip install -qU langchain langchain-community langchain-core langchain-ollama
curl -fsSL https://ollama.com/install.sh | sh
```

Depois o notebook inicia o servidor do Ollama em:

```text
http://localhost:11434
```

## Como Usar

### 1. Preparar os dados do MLCQ

Abra o notebook:

```text
notebooks/data_processing.ipynb
```

No Colab, monte o Google Drive e ajuste o caminho do arquivo bruto:

```python
file_path = "/content/drive/MyDrive/.../dados/raw/mlcq-db/MLCQCodeSmellSamples.csv"
```

Também ajuste o diretório de saída:

```python
base_output_dir = Path("/content/drive/MyDrive/.../dados/processed/mlcq-db")
```

O notebook percorre cada combinação de:

- smell: `feature envy`, `long method`, `blob`, `data class`;
- severidade: `none`, `minor`, `major`, `critical`.

Para cada combinação, ele tenta salvar até 10 exemplos com no máximo 150 linhas de código.

### 2. Executar detecção com um agente

Abra:

```text
notebooks/code_smell_detect_single_agent.ipynb
```

Configure os parâmetros no widget do notebook:

```python
csv_path = "/content/drive/MyDrive/.../dados/processed/mlcq-db/blob/critical/20260623_124646.csv"
definitions_path = "/content/drive/MyDrive/.../dados/code-smell-definition/code_smell_definitions_and_refactorings.txt"
smell = "Blob"
model = "gpt-oss"
temperature = 0.5
base_url = "http://localhost:11434"
```

O notebook:

1. carrega a definição do smell;
2. baixa o modelo com `ollama pull`;
3. executa o prompt para cada linha do CSV;
4. salva a resposta na coluna `Output`;
5. gera um CSV em `/content/output_<smell>.csv`;
6. gera o log `agentes.txt`.

### 3. Executar detecção com dois agentes

Abra:

```text
notebooks/code_smell_detect_double_agent.ipynb
```

Configure os mesmos parâmetros principais:

```python
csv_path = "/content/drive/MyDrive/.../dados/processed/mlcq-db/blob/none/20260710_190151.csv"
definitions_path = "/content/drive/MyDrive/.../dados/code-smell-definition/code_smell_definitions_and_refactorings.txt"
smell = "Blob"
model = "phi4"
temperature = 0.5
base_url = "http://localhost:11434"
```

Neste fluxo:

1. o primeiro agente responde se o código contém o smell;
2. o segundo agente avalia se a resposta do primeiro agente está correta;
3. se o avaliador discordar, o feedback volta para o detector;
4. o processo repete por até 3 iterações;
5. o resultado final é salvo em `Output`.

O CSV final pode conter colunas como:

- `1° - Detection`
- `1° - Evaluation`
- `1° - Detected smell?`
- `1° - Evaluator agrees?`
- `2° - Detection`
- `2° - Evaluation`
- `Output`

## Formato dos Datasets

### MLCQ bruto

Arquivo:

```text
dados/raw/mlcq-db/MLCQCodeSmellSamples.csv
```

Colunas importantes:

- `id`
- `smell`
- `severity`
- `type`
- `code_name`
- `repository`
- `commit_hash`
- `path`
- `start_line`
- `end_line`
- `link`

O notebook `data_processing.ipynb` usa `link`, `start_line` e `end_line` para baixar e recortar o código diretamente do GitHub.

### CSV processado

Os notebooks de detecção esperam uma coluna `Code` com o trecho de código a ser analisado. Também usam ou atualizam as colunas `LLM`, `Date`, `Code Smell` e `Output`.

### Dataset original

Os arquivos em `dados/raw/original-work` usam colunas como:

- `Id`
- `LLM`
- `Date`
- `Code Smell`
- `Language`
- `Project`
- `URL`
- `Method`
- `Test Code`
- `Line Count`

Em resultados desse dataset, a resposta do modelo aparece em `Output`.

## Modelos Usados nos Resultados

Os resultados existentes incluem execuções com modelos como:

- `phi4`
- `gemma4`
- `phi-4-14B`
- `gemma-2-9B`
- `gpt-oss-20B`

Os nomes dos modelos devem existir no Ollama ou ser adaptados para o nome disponível no ambiente onde o notebook será executado.

## Adicionando um Novo Code Smell

Para adicionar um novo smell ao fluxo:

1. Inclua uma nova definição em `dados/code-smell-definition/code_smell_definitions_and_refactorings.txt`.
2. Use o mesmo formato `code_smell_name` e `code_smell_definition`.
3. Ajuste a lista de opções do widget `smell` nos notebooks de detecção, se necessário.
4. Garanta que o CSV de entrada tenha uma coluna `Code`.
5. Execute o notebook de agente único ou duplo.

## Executando Fora do Colab

Também é possível adaptar os notebooks para execução local. Para isso:

1. Instale as dependências Python.
2. Instale e inicie o Ollama localmente.
3. Baixe o modelo desejado com `ollama pull <modelo>`.
4. Substitua os caminhos `/content/drive/MyDrive/...` por caminhos locais do repositório.
5. Execute as células dos notebooks.

Exemplo de caminhos locais:

```python
csv_path = "dados/processed/mlcq-db/blob/major/20260710_190151.csv"
definitions_path = "dados/code-smell-definition/code_smell_definitions_and_refactorings.txt"
base_url = "http://localhost:11434"
```

## Observações

- Os notebooks atuais têm caminhos absolutos de Google Drive. Antes de executar, ajuste esses caminhos para o seu ambiente.
- O processamento do MLCQ depende de acesso à internet para baixar arquivos do GitHub.
- As amostras processadas descartam trechos com mais de 150 linhas.
- O arquivo `agentes.txt` é sobrescrito a cada execução no ambiente atual do notebook.
- Os CSVs de resultado em `resultados/` representam execuções já realizadas e podem ser usados para análise sem rodar os modelos novamente.
