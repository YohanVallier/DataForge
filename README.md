<a id="top"></a>

<div align="center">

# 🔬 DataForge · VALLIER.FLUX

### Reusable data cleaning, ETL and modeling toolkit · Kit reutilizável de limpeza, ETL e modelos

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Limpa%2C+transforma+e+salva+tabelas;ETL+de+CSV%2C+Parquet+e+SQL;Modelos+scikit-learn+prontos;Fun%C3%A7%C3%B5es+pequenas+e+test%C3%A1veis" alt="Project Typing Banner" />

<p>
  <kbd>🧪 Projeto demonstrável em desenvolvimento</kbd>&nbsp;<kbd>🐍 Python 3.10+</kbd>&nbsp;<kbd>📄 MIT License</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=py,githubactions,git&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>

## 🇺🇸 English Documentation

> **Small, typed functions for the boring part of data work.**

DataForge is a Python package with reusable pieces for the part that comes before any analysis: reading CSV and Parquet, normalizing column names, handling missing values, running an extract-transform-load pipeline and training a scikit-learn model. It is the generic toolbox behind the spreadsheet work done in [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline).

> [!NOTE]
> A **demonstrable project still in development**, with no real client so far and no business metric.

<p align="center">
  <kbd><a href="#en-overview">🎯 Overview</a></kbd>
  <kbd><a href="#en-features">✨ Features</a></kbd>
  <kbd><a href="#en-architecture">🏗️ Architecture</a></kbd>
  <kbd><a href="#en-install">🚀 Install</a></kbd>
  <kbd><a href="#en-usage">💻 Usage</a></kbd>
  <kbd><a href="#en-limits">🛡️ Limits</a></kbd>
  <kbd><a href="#en-license">📄 License</a></kbd>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
<tr>
<td width="50%" valign="top">
<h4>Problem</h4>
<ul>
<li>Every project re-writes the same cleaning and ETL code.</li>
<li>Column names, dtypes and nulls eat most of the time.</li>
<li>Model training boilerplate gets copy-pasted.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Who it is for</h4>
<ul>
<li>Python developers who need a ready-made cleaning and ETL layer.</li>
<li>Anyone converting messy CSV exports into clean Parquet or SQL.</li>
<li>People learning how a data package is organized internally.</li>
</ul>
</td>
</tr>
</table>

<a id="en-key-features"></a>
### ✨ Key Features

<table>
<tr>
<td width="50%" valign="top">
<h4>Data handling</h4>
<ul>
<li><code>load_csv</code>, <code>load_parquet</code>, <code>save_dataframe</code>.</li>
<li><code>clean_dataframe</code> with optional column normalization and duplicate removal.</li>
<li>Missing-value strategies: <code>drop</code>, <code>mean</code>, <code>median</code>, <code>zero</code>, <code>ffill</code>, <code>bfill</code>.</li>
<li>Feature/target split helpers.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>ETL & modeling</h4>
<ul>
<li><code>extract</code>, <code>transform</code>, <code>load</code> and <code>run_etl_pipeline</code> over CSV, Parquet and SQL.</li>
<li>Structured <code>ETLResult</code> with row counts and applied steps.</li>
<li>Five model presets: logistic/linear regression, decision tree, random forest, gradient boosting.</li>
<li>Cross-validation, evaluation, save and load.</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>Visualization</h4>
<ul>
<li><code>plot_distribution</code> (hist, kde, box).</li>
<li><code>plot_correlation_matrix</code>, <code>plot_time_series</code>, <code>plot_bar</code>.</li>
<li><code>save_figure</code> for Matplotlib and Plotly figures.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Command line</h4>
<ul>
<li><code>python -m DataForge info</code> prints version and configuration.</li>
<li><code>python -m DataForge etl origem.csv destino.parquet</code> runs a pipeline.</li>
<li>Same entry point exposed as the <code>data-science-portfolio</code> script.</li>
</ul>
</td>
</tr>
</table>

<a id="en-technology-stack"></a>
### 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| Runtime | Python 3.10+ |
| Data | pandas, numpy, pyarrow |
| Modeling | scikit-learn, xgboost |
| ETL to SQL | SQLAlchemy |
| Charts | matplotlib, seaborn, plotly |
| Excel | openpyxl |
| Declared extras | streamlit, requests, beautifulsoup4 |
| Tests | pytest, pytest-cov |

<a id="en-architecture-flows"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
    S[CSV · Parquet · SQL] --> X[extract]
    X --> T[transform<br/>clean · dedupe · nulls]
    T --> L[load<br/>CSV · Parquet · SQL]
    X --> M[modeling<br/>train · evaluate · cross-validate]
    X --> V[visualization<br/>distribution · correlation · time series]
    L --> R[(ETLResult)]
```

```mermaid
flowchart TD
    C[clean_dataframe] --> N[normalize columns]
    N --> D[drop duplicates]
    D --> NUL{missing_strategy?}
    NUL -->|none| OUT[clean DataFrame]
    NUL -->|drop · mean · median · zero · ffill · bfill| FILL[apply strategy]
    FILL --> OUT
```

<a id="en-prerequisites-installation-configuration"></a>
### 🚀 Prerequisites, Installation & Configuration

<details>
<summary><strong>Installation</strong></summary>

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"
cp .env.example .env
```
</details>

<details>
<summary><strong>Configuration</strong></summary>

Settings live in `config/settings.py` and are read from the environment. The `.env` file is not versioned.
</details>

<a id="en-usage-commands-examples"></a>
### 💻 Usage, Commands & Examples

```bash
python -m DataForge info
python -m DataForge etl dados.csv dados_limpos.parquet
```

<details>
<summary><strong>Python example</strong></summary>

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True, missing_strategy="ffill")

resultado = run_etl_pipeline("dados.csv", "dados_limpos.parquet")
print(resultado.rows_extracted, resultado.rows_loaded)
```
</details>

<details>
<summary><strong>Custom transformation steps</strong></summary>

```python
import pandas as pd
from DataForge.services.etl import transform

def add_margin(df: pd.DataFrame) -> pd.DataFrame:
    df = df.copy()
    df["margem"] = df["preco"] - df["custo"]
    return df

final = transform(df, steps=[("add_margin", add_margin)])
```
</details>

<a id="en-security-limitations"></a>
### 🛡️ Security & Limitations

<table>
<tr>
<td width="50%" valign="top">
<h4>Security notes</h4>
<ul>
<li>SQL access requires an explicit connection string provided by the caller.</li>
<li>Model persistence uses <code>pickle</code>; only load files you produced.</li>
<li>No credentials are stored in the repository.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitations</h4>
<ul>
<li>Version <code>0.1.0</code>, alpha.</li>
<li>Plotly image export depends on the engine required by Plotly on the machine.</li>
<li>Libraries declared as dependencies are not the same as finished examples.</li>
<li>No end-to-end sales, churn or forecast study in this repository.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Demonstrable project in development, no real client so far, no business metric.

<a id="en-roadmap"></a>
### 🗺️ Roadmap

<table>
<tr>
<td width="33%" valign="top"><h4>Next</h4><ul><li>Document Plotly image export</li><li>Expand CLI commands</li></ul></td>
<td width="33%" valign="top"><h4>Later</h4><ul><li>End-to-end example notebook</li><li>Safer model serialization option</li></ul></td>
<td width="33%" valign="top"><h4>Open</h4><ul><li>Trim unused dependencies</li></ul></td>
</tr>
</table>

<a id="en-license"></a>
### 📄 License

MIT — see [`LICENSE`](LICENSE). History in `CHANGELOG.md`; review notes in `AUDIT_REPORT.md`.

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)</p>

---

<a id="portugues"></a>

## 🇧🇷 Documentação em Português

> **Funções pequenas e tipadas para a parte chata do trabalho com dados.**

O DataForge é um pacote Python com peças reutilizáveis para a etapa que vem antes de qualquer análise: ler CSV e Parquet, normalizar nome de coluna, tratar valor ausente, executar um pipeline de extração, transformação e carga e treinar um modelo scikit-learn. É a caixa de ferramentas genérica por trás do trabalho com planilhas do [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline).

> [!NOTE]
> **Projeto demonstrável em desenvolvimento**, sem cliente real até o momento e sem métrica de negócio.

<p align="center">
  <kbd><a href="#pt-overview">🎯 Visão Geral</a></kbd>
  <kbd><a href="#pt-features">✨ Funcionalidades</a></kbd>
  <kbd><a href="#pt-architecture">🏗️ Arquitetura</a></kbd>
  <kbd><a href="#pt-install">🚀 Instalação</a></kbd>
  <kbd><a href="#pt-usage">💻 Uso</a></kbd>
  <kbd><a href="#pt-limits">🛡️ Limites</a></kbd>
  <kbd><a href="#pt-license">📄 Licença</a></kbd>
</p>

<a id="pt-visão-geral"></a>
### 🎯 Visão Geral

<table>
<tr>
<td width="50%" valign="top">
<h4>Problema</h4>
<ul>
<li>Cada projeto reescreve o mesmo código de limpeza e ETL.</li>
<li>Nome de coluna, tipo e valor nulo consomem a maior parte do tempo.</li>
<li>O treino de modelo é copiado e colado de um lado para o outro.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Para quem é</h4>
<ul>
<li>Quem desenvolve em Python e precisa de uma camada de limpeza e ETL pronta.</li>
<li>Quem converte exportação de CSV bagunçada em Parquet ou SQL limpo.</li>
<li>Quem está estudando como um pacote de dados é organizado por dentro.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-principais-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
<tr>
<td width="50%" valign="top">
<h4>Manuseio de dados</h4>
<ul>
<li><code>load_csv</code>, <code>load_parquet</code>, <code>save_dataframe</code>.</li>
<li><code>clean_dataframe</code> com normalização de coluna e remoção de duplicata opcionais.</li>
<li>Estratégias de nulo: <code>drop</code>, <code>mean</code>, <code>median</code>, <code>zero</code>, <code>ffill</code>, <code>bfill</code>.</li>
<li>Ajudantes para separar atributo e alvo.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>ETL e modelagem</h4>
<ul>
<li><code>extract</code>, <code>transform</code>, <code>load</code> e <code>run_etl_pipeline</code> em CSV, Parquet e SQL.</li>
<li><code>ETLResult</code> estruturado com contagem de linhas e etapas aplicadas.</li>
<li>Cinco presets: regressão logística/linear, árvore de decisão, random forest, gradient boosting.</li>
<li>Validação cruzada, avaliação, salvar e carregar.</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h4>Visualização</h4>
<ul>
<li><code>plot_distribution</code> (hist, kde, box).</li>
<li><code>plot_correlation_matrix</code>, <code>plot_time_series</code>, <code>plot_bar</code>.</li>
<li><code>save_figure</code> para figura Matplotlib e Plotly.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Linha de comando</h4>
<ul>
<li><code>python -m DataForge info</code> imprime versão e configuração.</li>
<li><code>python -m DataForge etl origem.csv destino.parquet</code> executa um pipeline.</li>
<li>Mesma entrada exposta como script <code>data-science-portfolio</code>.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-stack-tecnológica"></a>
### 🧰 Stack Tecnológica

| Camada | Tecnologia |
| --- | --- |
| Runtime | Python 3.10+ |
| Dados | pandas, numpy, pyarrow |
| Modelagem | scikit-learn, xgboost |
| ETL para SQL | SQLAlchemy |
| Gráficos | matplotlib, seaborn, plotly |
| Excel | openpyxl |
| Extras declarados | streamlit, requests, beautifulsoup4 |
| Testes | pytest, pytest-cov |

<a id="pt-arquitetura-e-fluxos"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
    S[CSV · Parquet · SQL] --> X[extract]
    X --> T[transform<br/>limpa · dedupe · nulos]
    T --> L[load<br/>CSV · Parquet · SQL]
    X --> M[modelagem<br/>treina · avalia · valida cruzado]
    X --> V[visualização<br/>distribuição · correlação · série temporal]
    L --> R[(ETLResult)]
```

```mermaid
flowchart TD
    C[clean_dataframe] --> N[normaliza colunas]
    N --> D[remove duplicatas]
    D --> NUL{missing_strategy?}
    NUL -->|nenhuma| OUT[DataFrame limpo]
    NUL -->|drop · mean · median · zero · ffill · bfill| FILL[aplica estratégia]
    FILL --> OUT
```

<a id="pt-pré-requisitos-instalação-e-configuração"></a>
### 🚀 Pré-requisitos, Instalação e Configuração

<details>
<summary><strong>Instalação</strong></summary>

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"
cp .env.example .env
```
</details>

<details>
<summary><strong>Configuração</strong></summary>

As configurações ficam em `config/settings.py` e são lidas do ambiente. O `.env` não entra no versionamento.
</details>

<a id="pt-uso-comandos-e-exemplos"></a>
### 💻 Uso, Comandos e Exemplos

```bash
python -m DataForge info
python -m DataForge etl dados.csv dados_limpos.parquet
```

<details>
<summary><strong>Exemplo em Python</strong></summary>

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True, missing_strategy="ffill")

resultado = run_etl_pipeline("dados.csv", "dados_limpos.parquet")
print(resultado.rows_extracted, resultado.rows_loaded)
```
</details>

<details>
<summary><strong>Etapas de transformação próprias</strong></summary>

```python
import pandas as pd
from DataForge.services.etl import transform

def add_margin(df: pd.DataFrame) -> pd.DataFrame:
    df = df.copy()
    df["margem"] = df["preco"] - df["custo"]
    return df

final = transform(df, steps=[("add_margin", add_margin)])
```
</details>

<a id="pt-segurança-e-limitações"></a>
### 🛡️ Segurança e Limitações

<table>
<tr>
<td width="50%" valign="top">
<h4>Notas de segurança</h4>
<ul>
<li>Acesso a SQL exige string de conexão fornecida por quem chama.</li>
<li>O modelo é salvo em <code>pickle</code>; carregue só arquivo que você gerou.</li>
<li>Nenhuma credencial fica no repositório.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitações</h4>
<ul>
<li>Versão <code>0.1.0</code>, alfa.</li>
<li>A exportação de imagem Plotly depende do motor exigido pela biblioteca na máquina.</li>
<li>Biblioteca declarada como dependência não é o mesmo que exemplo pronto.</li>
<li>Não há estudo de vendas, churn ou previsão neste repositório.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Projeto demonstrável em desenvolvimento, sem cliente real até o momento, sem métrica de negócio.

<a id="pt-roadmap"></a>
### 🗺️ Roadmap

<table>
<tr>
<td width="33%" valign="top"><h4>A seguir</h4><ul><li>Documentar exportação de imagem Plotly</li><li>Ampliar comandos da CLI</li></ul></td>
<td width="33%" valign="top"><h4>Depois</h4><ul><li>Notebook de exemplo ponta a ponta</li><li>Opção de serialização de modelo mais segura</li></ul></td>
<td width="33%" valign="top"><h4>Aberto</h4><ul><li>Remover dependências não usadas</li></ul></td>
</tr>
</table>

<a id="pt-licença"></a>
### 📄 Licença

MIT — veja [`LICENSE`](LICENSE). Histórico em `CHANGELOG.md`; notas de revisão em `AUDIT_REPORT.md`.

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://wa.me/5521965156704">💬 WhatsApp</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)</p>
