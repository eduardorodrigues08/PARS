# Análise de Dados do SIASUS para Apoio à Gestão Municipal de Saúde de Ijuí/RS

Projeto acadêmico da disciplina **Programação para Ciência de Dados**, voltado à organização, exploração, análise e visualização de dados do **Sistema de Informações Ambulatoriais do SUS (SIASUS)**, disponibilizados pelo **DATASUS**.

O trabalho utiliza **MySQL**, **Python**, **Pandas**, **Matplotlib** e **Seaborn** para transformar registros de produção ambulatorial em indicadores que possam apoiar o planejamento, o monitoramento e a avaliação de serviços de saúde em **Ijuí/RS** e na região.

## 1. Objetivo

Desenvolver uma solução que integre armazenamento relacional, tratamento de dados, cálculo de indicadores e visualizações para responder a perguntas como:

- Quais procedimentos ambulatoriais concentram maior volume de produção?
- Como variam as quantidades **apresentadas** e **aprovadas** ao longo das competências?
- Quais estabelecimentos registram maior produção ambulatorial?
- Como os registros se distribuem por sexo, faixa etária, diagnóstico e ocupação profissional?
- Qual é a participação de residentes de outros municípios na produção registrada em Ijuí?
- Qual é a diferença entre os valores **apresentados** e **aprovados**?

## 2. Origem e recorte dos dados

**Fonte:** DATASUS — Sistema de Informações Ambulatoriais do SUS (SIASUS).  
**Base principal:** arquivos de produção ambulatorial do Rio Grande do Sul, identificados como `PARS`.  
**Competências trabalhadas:** junho, julho e agosto de 2026 (`202606`, `202607` e `202608`).  
**Recorte da análise:** produção ambulatorial relacionada ao município de Ijuí/RS, com apoio de cadastros e tabelas auxiliares.

Os arquivos originais são distribuídos em formato `.dbc`. O fluxo de preparação utilizado foi:

```text
DATASUS (.dbc)
      ↓
TABWIN / descompactação (.dbf)
      ↓
Conversão para CSV (.csv)
      ↓
Importação em lote no MySQL
      ↓
Consultas SQL e objeto pa_ijui
      ↓
Análise com Pandas
      ↓
Visualizações e interpretação
```

**Premissa desta documentação:** considera-se a base utilizada no trabalho devidamente carregada e validada, **sem duplicações indevidas**. As rotinas de verificação descritas abaixo permitem conferir a carga antes de reproduzir as análises.

## 3. Tecnologias

| Tecnologia | Finalidade |
| --- | --- |
| MySQL 8 | Armazenamento relacional, consultas e agregações |
| MySQL Workbench / cliente MySQL | Administração e execução dos scripts SQL |
| TABWIN | Conversão dos arquivos do DATASUS de DBC para DBF |
| Python 3 | Execução das rotinas de tratamento e análise |
| Pandas | DataFrames, limpeza, agrupamentos e indicadores |
| mysql-connector-python | Conexão entre Python e MySQL |
| Matplotlib | Gráficos comparativos e temporais |
| Seaborn | Visualizações estatísticas, incluindo mapas de calor |
| Jupyter Notebook / Google Colab | Ambiente de desenvolvimento e apresentação das análises |

## 4. Estrutura do banco de dados

O banco usado no projeto chama-se **`dbsia2`**. Sua estrutura inclui os seguintes objetos:

| Tabela ou objeto | Papel no projeto |
| --- | --- |
| `pars` | Registros principais da produção ambulatorial: competência, estabelecimento, procedimento, quantidades e valores |
| `cadgerrs` | Informações cadastrais de estabelecimentos de saúde do RS |
| `cbo` | Códigos e descrições de ocupações profissionais |
| `cid` | Códigos e descrições de diagnósticos |
| `dimtempo` | Organização temporal para análises mensais, bimestrais e trimestrais |
| `pa_ijui` | Objeto de consulta integrado para as análises relacionadas a Ijuí |
| `procedimentos` | Cadastro e descrições dos procedimentos |
| `rl_municip_micibge` | Relacionamento entre diferentes códigos municipais |
| `tb_micibge` | Referências de identificação dos municípios |
| `tb_municip` | Cadastro e identificação de municípios |

A tabela **`pars`** é a principal fonte de fatos. As demais enriquecem as informações com descrições de procedimentos, estabelecimentos, diagnósticos, ocupações, períodos e municípios. A consulta **`pa_ijui`** facilita o acesso aos dados integrados; sua definição SQL deve ser consultada para confirmar os relacionamentos e filtros aplicados.

### Campos principais da produção ambulatorial

| Campo da `pars` | Utilização |
| --- | --- |
| `pa_mvm` | Competência (ano/mês) |
| `pa_coduni` | Código do estabelecimento |
| `pa_proc_id` | Código do procedimento |
| `pa_cbocod` | Código da ocupação profissional |
| `pa_cidpri` | Diagnóstico principal, quando registrado |
| `pa_sexo`, `pa_idade` | Características demográficas registradas |
| `pa_qtdpro`, `pa_qtdapr` | Quantidades apresentada e aprovada |
| `pa_valpro`, `pa_valapr` | Valores apresentado e aprovado |

## 5. Preparação e carga do banco

1. **Obtenção:** download dos arquivos `PARS` do DATASUS e das tabelas auxiliares necessárias.
2. **Conversão:** descompactação de `.dbc` para `.dbf` com TABWIN e conversão dos arquivos volumosos para `.csv`.
3. **Modelagem:** criação das tabelas e revisão de tipos de dados, relacionamentos e índices.
4. **Importação:** carregamento dos CSVs no MySQL com `LOAD DATA INFILE`.
5. **Validação:** inspeção das colunas, contagem de registros, verificação das competências e consistência dos campos.
6. **Integração:** construção/uso da dimensão temporal e do objeto `pa_ijui` para consultas analíticas.

Exemplo de carga fornecido como referência no enunciado da atividade:

```sql
LOAD DATA INFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/PARS2608.csv'
INTO TABLE pars
CHARACTER SET latin1
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 ROWS;
```

> **Atenção:** este é um exemplo de importação, não um comando para repetir indiscriminadamente. Antes de carregar um arquivo, confira o nome, o formato, a estrutura da tabela e se a competência já foi importada.

### Consultas de conferência

```sql
USE dbsia2;
SHOW TABLES;
SHOW COLUMNS FROM pars;

-- Quantidade de linhas por competência
SELECT pa_mvm, COUNT(*) AS total_registros
FROM pars
GROUP BY pa_mvm
ORDER BY pa_mvm;

-- Amostra dos dados integrados
SELECT * FROM pa_ijui LIMIT 10;
```

## 6. Exploração e preparação no Python

A etapa de análise exploratória examina as dimensões dos conjuntos de dados, tipos de variáveis, valores ausentes, valores inválidos, distribuições e estatísticas descritivas. O tratamento numérico inclui campos como `pa_qtdpro`, `pa_qtdapr`, `pa_valpro` e `pa_valapr`.

Operações empregadas nas rotinas de análise:

```python
# Exemplos de operações sobre um DataFrame já carregado
print(df.shape)
print(df.info())
print(df.isna().sum())
print(df.describe(include='all'))

colunas_numericas = ['pa_qtdpro', 'pa_qtdapr', 'pa_valpro', 'pa_valapr']
for coluna in colunas_numericas:
    if coluna in df.columns:
        df[coluna] = pd.to_numeric(df[coluna], errors='coerce')
```

Tratamentos de campos ausentes ou inconsistentes devem respeitar as regras e a modalidade de registro do SIASUS: **um valor vazio nem sempre corresponde a um erro**.

## 7. Indicadores e questões analisáveis

| Eixo | Indicadores e perguntas |
| --- | --- |
| Produção | Quantidade apresentada e aprovada; diferença e percentual de aprovação |
| Tempo | Comparação por mês, bimestre e trimestre; variações entre competências |
| Estabelecimentos | Ranking por volume; concentração da produção; diferenças entre apresentado e aprovado |
| Procedimentos | Procedimentos mais frequentes; distribuição por categoria; valores associados |
| Perfil demográfico | Distribuição por sexo e faixas etárias |
| Diagnósticos | Frequências dos CIDs registrados, quando disponíveis |
| Ocupações | Produção associada aos códigos CBO |
| Regionalização | Distribuição segundo município de residência informado |
| Financeiro | Valores apresentados, aprovados e diferenças por período e categoria |
| Qualidade | Valores ausentes, consistência de campos e verificações de integridade |

Exemplo de consulta para produção mensal:

```sql
SELECT
    pa_mvm AS competencia,
    SUM(pa_qtdpro) AS quantidade_apresentada,
    SUM(pa_qtdapr) AS quantidade_aprovada,
    ROUND(SUM(pa_valpro), 2) AS valor_apresentado,
    ROUND(SUM(pa_valapr), 2) AS valor_aprovado
FROM dbsia2.pars
GROUP BY pa_mvm
ORDER BY pa_mvm;
```

> Essa consulta considera **toda a tabela `pars`**. Para resultados específicos de Ijuí, aplique o filtro municipal adequado ou utilize `pa_ijui`, após conferir sua definição.

## 8. Visualizações

Os indicadores podem ser apresentados por meio de:

| Visualização | Interpretação esperada |
| --- | --- |
| Barras: apresentado × aprovado | Diferenças em quantidades e, separadamente, em valores financeiros |
| Linhas: produção por competência | Mudanças da produção entre os meses disponíveis |
| Barras horizontais: estabelecimentos | Unidades com maior volume registrado |
| Barras horizontais: procedimentos | Procedimentos de maior frequência ou valor |
| Barras horizontais: municípios | Origem municipal informada nos registros |
| Histograma: idades | Distribuição por intervalos etários |
| Mapa de calor: faixa etária × sexo | Concentração das combinações demográficas |
| Barras: valores ausentes | Atributos que exigem maior atenção quanto ao preenchimento |

Os gráficos devem apresentar **título, legenda (quando necessária), identificação dos eixos e unidades**. Quantidades e valores em reais não devem ser representados como se fossem a mesma medida.

## 9. Como executar o projeto

### Pré-requisitos

- MySQL Server 8 instalado e com o banco `dbsia2` carregado.
- Python 3 e acesso ao ambiente de análise (Jupyter Notebook ou Google Colab, conforme o ambiente adotado).
- Scripts SQL e Python do projeto disponíveis localmente.

### Instalação das bibliotecas Python

```bash
python -m pip install pandas mysql-connector-python matplotlib seaborn jupyter
```

### Execução

1. Conecte-se ao MySQL e selecione o banco `dbsia2`.
2. Execute os scripts SQL de criação/carga apenas se estiver reconstruindo o ambiente do zero, na ordem definida pelo projeto.
3. Confira os dados com as consultas de validação da seção 5.
4. Configure as credenciais no arquivo de conexão Python, **sem publicá-las no GitHub**. No fluxo utilizado no trabalho, a conexão pode solicitar usuário e senha durante a execução.
5. Abra o notebook ou execute o script Python de análise do repositório.
6. Gere os indicadores e gráficos, registrando as competências e filtros usados.

**Scripts de referência do trabalho:** `04-gera-dimtempo-mysql.sql` (dimensão temporal), `view.sql` (definição da consulta integrada, conforme a versão do projeto) e `conexao.py` (rotina de conexão Python). Os nomes e caminhos devem corresponder aos arquivos efetivamente incluídos no repositório.

### Cuidados ao publicar no GitHub

Não versionar senhas, arquivos de configuração com credenciais, dumps do banco ou bases de dados brutas volumosas. É recomendável incluir um `.gitignore` com regras como:

```gitignore
.env
.venv/
__pycache__/
*.pyc
*.dbc
*.dbf
*.csv
*.sql.gz
*.ibd
.ipynb_checkpoints/
```

Caso algum CSV **pequeno e anonimizado** seja necessário para testes, crie uma exceção específica no `.gitignore` e documente sua finalidade.

## 10. Limitações e interpretação responsável

- **Registros não equivalem necessariamente a pacientes únicos ou atendimentos individuais.** Uma linha pode corresponder a mais de uma unidade de procedimento.
- **Valores aprovados não equivalem automaticamente a valores pagos ou ao custo efetivo** dos serviços.
- **Diagnósticos registrados não representam, isoladamente, prevalência de doenças** na população.
- **Dados faltantes não são necessariamente erros**: o preenchimento depende da modalidade e das regras do sistema.
- **Comparações entre períodos incompletos exigem ressalva.** Junho–agosto de 2026 permite comparações mensais iniciais, mas não uma análise robusta de sazonalidade anual.
- Os resultados devem ser interpretados como **produção ambulatorial registrada e processada** no SIASUS, dentro do recorte adotado.

## 11. Entregáveis acadêmicos

Conforme o enunciado da atividade, a entrega reúne:

- Scripts SQL utilizados na criação, na carga e na consulta dos dados;
- Código Python de conexão, exploração, tratamento e análise;
- Gráficos e interpretação dos resultados;
- Este `README.md`, com finalidade, fonte de dados, período analisado e instruções de execução;
- Apresentação demonstrando integração entre banco, indicadores e visualizações.

## 12. Referências

- **DATASUS** — Sistema de Informações Ambulatoriais do SUS (SIASUS), arquivos de produção ambulatorial e tabelas auxiliares: https://datasus.saude.gov.br/
- **MySQL** — Documentação de `LOAD DATA`: https://dev.mysql.com/doc/refman/8.4/en/load-data.html
- **Pandas** — https://pandas.pydata.org/docs/
- **Matplotlib** — https://matplotlib.org/stable/
- **Seaborn** — https://seaborn.pydata.org/
- **Material didático:** *T3 — Análise de Dados do SIASUS para Apoio à Gestão Municipal de Saúde* e *Aula 15 — Visualização dos Dados e Interpretação dos Resultados*.

---

**Projeto acadêmico — Programação para Ciência de Dados | Ijuí/RS | 2026**
