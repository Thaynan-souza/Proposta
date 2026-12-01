# Análise Socioeconômica e de Saúde — TCC

Repositório do projeto de TCC (IFSP — Análise e Desenvolvimento de Sistemas) dedicado à exploração e integração de bases de dados públicas de saúde e indicadores territoriais no estado de São Paulo.

## Resumo para Avaliação (O que foi feito até agora)

Até o momento, o trabalho avançou na **aquisição, transformação e análise exploratória da base SIH/SUS de São Paulo (2025)**, com geração de tabelas e gráficos. **A etapa de integração e análise com os arquivos CSV socioeconômicos/demográficos do IBGE (`Socioeconomico/`) ainda não foi realizada** e fica registrada como próxima fase.

### 1. O que já foi feito
- **Extração e transformação do SIH/SUS (`tcc-datasus/SIH/src/`):**
  - `extract.py`: estrutura para baixar e converter arquivos mensais de internações hospitalares do SIH/SUS (`RD` de SP).
  - `transform.py`: processamento em lotes (`chunksize`) com renomeação de colunas, padronização do código de município de residência (6 dígitos) e marcação inicial de internações relacionadas a saneamento (`A0`, `A27`, `B65`, `A90`, `A91`) vs. outras causas, gerando `tcc-datasus/SIH/data/raw/sih_sp_2025_processado.csv`.
  - `main.py`: orquestração do pipeline.
- **Análise exploratória (`tcc-datasus/SIH/notebooks/01_exploracao_sih.ipynb`):**
  - Análise de internações relacionadas ao saneamento vs. outras causas (volume, custo médio, mediana estimada, UTI, óbitos e CIDs principais).
  - Análise por capítulos/letras da CID-10, maiores valores individuais de internação, estratificação por UTI (`Valor_UTI > 0`) vs. sem UTI e faixas de tempo de permanência (`Quantidade_Diarias`).
  - Validação de datas (`Data_Internacao` vs. `Data_Saida`) e consistência de idade (`Idade` vs. `Data_Nascimento` e `Data_Internacao`).
  - Recortes financeiro, territorial (municípios, prefixos de CEP, proporção de saneamento por região e auditoria de CEP na capital `355030`) e demográfico (faixa etária, sexo e raça/cor).
- **Saídas geradas (`tcc-datasus/SIH/outputs/relatorios_sih_2025/`):**
  - Tabelas exportadas em `csv/` e gráficos em `graficos/` (`01_saneamento_custos.png` a `07_perfil_demografico.png`).

### 2. O que ainda não foi feito (Pendências)
- **Processamento e cruzamento dos CSVs do IBGE (`Socioeconomico/`):** os arquivos socioeconômicos/demográficos ainda não foram carregados, tratados nem cruzados por código de município com os dados do SIH 2025.
- **Indicadores populacionais e correlações socioeconômicas:** cálculo de taxas por habitante e análises integradas entre condições socioeconômicas/saneamento e demanda hospitalar dependem da etapa do IBGE.

## Estrutura de Pastas

```text
Proposta/
├── Socioeconomico/                  # Bases socioeconômicas / IBGE (cruzamento ainda não executado)
├── tcc-datasus/
│   └── SIH/
│       ├── data/
│       │   └── raw/
│       │       └── sih_sp_2025_processado.csv
│       ├── notebooks/
│       │   └── 01_exploracao_sih.ipynb
│       ├── outputs/
│       │   └── relatorios_sih_2025/
│       │       ├── csv/
│       │       └── graficos/
│       └── src/
│           ├── extract.py
│           ├── transform.py
│           └── main.py
├── requirements.txt
├── requirements_sem_pysus.txt
└── README.md

## Base Processada (`sih_sp_2025_processado.csv`) e Notebook Exploratório (`01_exploracao_sih.ipynb`)

- **Base processada (`tcc-datasus/SIH/data/raw/sih_sp_2025_processado.csv`):**
  - É o arquivo CSV gerado pelo processamento em lotes (`chunksize`) em `tcc-datasus/SIH/src/transform.py` (separador `;` e codificação UTF-8), reunindo os registros estaduais de internações hospitalares do SIH/SUS em São Paulo (2025).
  - Padroniza campos relevantes da AIH/SIH (diagnósticos CID, valores de internação e UTI, quantidade de diárias, datas, idade, sexo, raça/cor, CEP, código de município de residência nos 6 primeiros dígitos e dados hospitalares).
  - Cria a coluna `Grupo_Saneamento`, marcando como `Relacionada ao Saneamento` os registros com prefixos `A0`, `A27`, `B65`, `A90` e `A91` e como `Outras Causas` os demais, antes do cruzamento com os CSVs do IBGE em `Socioeconomico/`.
- **Notebook exploratório (`tcc-datasus/SIH/notebooks/01_exploracao_sih.ipynb`):**
  - É o caderno Jupyter executado no `.venv` que lê `sih_sp_2025_processado.csv` em lotes de `100.000` linhas para evitar estouro de memória.
  - Analisa saneamento vs. outras causas, capítulos/letras da CID-10, maiores internações individuais, uso de UTI, tempo de permanência, validação de datas/idade e recortes financeiro, territorial (municípios, prefixos de CEP, proporção de saneamento e auditoria de CEP na capital `355030`) e demográfico.
  - Exporta as tabelas para `tcc-datasus/SIH/outputs/relatorios_sih_2025/csv/` e os gráficos para `tcc-datasus/SIH/outputs/relatorios_sih_2025/graficos/` (`01_saneamento_custos.png` a `07_perfil_demografico.png`), preparando a base para a futura integração com os dados do IBGE.