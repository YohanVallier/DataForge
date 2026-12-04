<a id="top"></a>
<div align="center">

# 🧪 DataForge
### Python Data Science Toolkit · Kit Python para dados

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Load+clean+and+model+tabular+data;Build+ETL+flows+and+charts;Keep+analysis+reproducible;Use+the+CLI+or+Python+API" alt="Project Typing Banner" />

<p>
  <kbd>🐍 Python 3.10+</kbd>&nbsp;
  <kbd>🧹 ETL + modeling</kbd>&nbsp;
  <kbd>📈 Charts and reports</kbd>&nbsp;
  <kbd>📄 MIT License</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=python,pandas,matplotlib,seaborn,plotly,sqlalchemy,git,github&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>
## 🇺🇸 English Documentation

> **A compact data-science toolkit for tabular data, ETL, modeling, and plotting.**

`DataForge` groups the plumbing that usually sits before analysis: reading, cleaning, transforming, modeling, and visualizing tabular data. It also exposes a small CLI so the same routines can run from scripts or shell commands.

<p align="center">
  <a href="#en-overview">Overview</a> ·
  <a href="#en-features">Features</a> ·
  <a href="#en-stack">Stack</a> ·
  <a href="#en-architecture">Architecture</a> ·
  <a href="#en-setup">Setup</a> ·
  <a href="#en-usage">Usage</a> ·
  <a href="#en-testing">Testing</a> ·
  <a href="#en-security">Security</a> ·
  <a href="#en-license">License</a>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>What it solves</h4>
      <ul>
        <li>Loads CSV and Parquet files with a single toolkit.</li>
        <li>Helps clean tables, split features, and train models without rewriting the same boilerplate.</li>
        <li>Provides plotting helpers for quick reports and presentations.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Who it's for</h4>
      <ul>
        <li>Python users who need repeatable data-prep helpers.</li>
        <li>Small projects that want ETL and modeling utilities in one package.</li>
        <li>People who prefer a simple CLI plus importable functions.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-features"></a>
### ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Data preparation</h4>
      <ul>
        <li>`load_csv`, `load_parquet`, and `save_dataframe` cover file I/O.</li>
        <li>`clean_dataframe` handles duplicates and missing values.</li>
        <li>`split_features_target` and `train_test_split_df` prepare training sets.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Modeling and visualization</h4>
      <ul>
        <li>Classification and regression helpers include logistic/linear, tree, random forest, and gradient boosting flows.</li>
        <li>`extract`, `transform`, `load`, and `run_etl_pipeline` build a reusable ETL layer.</li>
        <li>Plot helpers cover distributions, correlation, time series, and bars.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-stack"></a>
### 🧰 Technology Stack

| Area | What is used |
| --- | --- |
| Runtime | Python 3.10+ |
| Data | pandas, numpy |
| Modeling | scikit-learn, XGBoost |
| Visualization | matplotlib, seaborn, plotly |
| Storage | SQLAlchemy, openpyxl, pyarrow |
| Quality | pytest |
| Optional app surface | Streamlit |

<a id="en-architecture"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
  A[CSV, Parquet, SQL, or API data] --> B[Load and normalize]
  B --> C[Clean dataframe\ndeduplicate and fill nulls]
  C --> D[Split features and target]
  D --> E[Train and evaluate model]
  C --> F[Create plots and figures]
  E --> G[Save model or predictions]
  F --> H[Save figure or report]
```

<a id="en-setup"></a>
### 🚀 Prerequisites, Installation & Configuration

<details>
<summary><strong>Local setup</strong></summary>

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
pytest
```

</details>

<details>
<summary><strong>Key environment variables</strong></summary>

| Variable | Purpose |
| --- | --- |
| `APP_ENV` | Application environment such as `development` or `production`. |
| `LOG_LEVEL` | Logging verbosity. |
| `LOG_FILE` | Optional log file path. |
| `DATABASE_URL` | SQLAlchemy-compatible connection string. |
| `API_BASE_URL` / `API_KEY` / `API_TIMEOUT_SECONDS` | External source settings when needed. |
| `DATA_RAW_DIR` / `DATA_INTERIM_DIR` / `DATA_PROCESSED_DIR` | Folder layout for data stages. |
| `REPORTS_DIR` | Output folder for generated reports. |
| `RANDOM_SEED` | Reproducibility seed. |
| `STREAMLIT_SERVER_PORT` | Local Streamlit port when used. |

</details>

<a id="en-usage"></a>
### 💻 Usage, Commands & Examples

```bash
python -m DataForge info
python -m DataForge etl origem.csv destino.parquet
data-science-portfolio
```

<details>
<summary><strong>Python example</strong></summary>

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True)
run_etl_pipeline("dados.csv", "dados_limpos.parquet")
```

</details>

The repository also includes `AUDIT_REPORT.md` and `CHANGELOG.md` for historical context.

<a id="en-testing"></a>
### 🧪 Testing & Quality

```bash
pytest
```

`pytest` is the main check in this repository. There is no separate CI workflow committed in the tree I inspected.

<a id="en-security"></a>
### 🛡️ Security & Limitations

> [!WARNING]
> `save_model` uses `pickle`, so loading artifacts from an untrusted source is unsafe.

- Plotly image export depends on the rendering engine available on the machine.
- Some declared dependencies, such as Streamlit, XGBoost, Requests, and BeautifulSoup, are library options rather than a finished product surface.
- The project is alpha-level and does not claim a business-ready analysis delivered to a client.

<a id="en-license"></a>
### 📄 License

MIT License (`LICENSE`).

[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)

---

<a id="portugues"></a>
## 🇧🇷 Documentação em Português

> **Um kit compacto de ciência de dados para dados tabulares, ETL, modelos e gráficos.**

`DataForge` agrupa a infraestrutura que normalmente fica antes da análise: leitura, limpeza, transformação, modelagem e visualização de dados tabulares. Ele também expõe uma CLI simples para executar as mesmas rotinas por script ou terminal.

<p align="center">
  <a href="#pt-visao-geral">Visão Geral</a> ·
  <a href="#pt-funcionalidades">Funcionalidades</a> ·
  <a href="#pt-stack">Stack</a> ·
  <a href="#pt-arquitetura">Arquitetura</a> ·
  <a href="#pt-configuracao">Pré-requisitos e Configuração</a> ·
  <a href="#pt-uso">Uso</a> ·
  <a href="#pt-testes">Testes</a> ·
  <a href="#pt-seguranca">Segurança</a> ·
  <a href="#pt-licenca">Licença</a>
</p>

<a id="pt-visao-geral"></a>
### 🎯 Visão Geral

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>O que resolve</h4>
      <ul>
        <li>Carrega arquivos CSV e Parquet com uma única caixa de ferramentas.</li>
        <li>Ajuda a limpar tabelas, separar atributos e treinar modelos sem reescrever boilerplate repetido.</li>
        <li>Entrega helpers de gráficos para relatórios e apresentações rápidas.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Para quem é</h4>
      <ul>
        <li>Pessoas que precisam de helpers repetíveis para preparação de dados em Python.</li>
        <li>Projetos pequenos que querem utilitários de ETL e modelagem em um pacote só.</li>
        <li>Quem prefere uma CLI simples junto com funções importáveis.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Preparação de dados</h4>
      <ul>
        <li>`load_csv`, `load_parquet` e `save_dataframe` cobrem leitura e escrita.</li>
        <li>`clean_dataframe` trata duplicatas e nulos.</li>
        <li>`split_features_target` e `train_test_split_df` preparam o conjunto de treino.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Modelagem e visualização</h4>
      <ul>
        <li>Os helpers de classificação e regressão incluem fluxos de logística/linear, árvore, random forest e gradient boosting.</li>
        <li>`extract`, `transform`, `load` e `run_etl_pipeline` montam uma camada ETL reaproveitável.</li>
        <li>Os gráficos cobrem distribuições, correlação, série temporal e barras.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-stack"></a>
### 🧰 Stack Tecnológica

| Área | O que é usado |
| --- | --- |
| Runtime | Python 3.10+ |
| Dados | pandas, numpy |
| Modelagem | scikit-learn, XGBoost |
| Visualização | matplotlib, seaborn, plotly |
| Armazenamento | SQLAlchemy, openpyxl, pyarrow |
| Qualidade | pytest |
| Superfície opcional de app | Streamlit |

<a id="pt-arquitetura"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
  A[Dados CSV, Parquet, SQL ou API] --> B[Carregar e normalizar]
  B --> C[Limpar dataframe\nremover duplicatas e preencher nulos]
  C --> D[Separar atributos e alvo]
  D --> E[Treinar e avaliar modelo]
  C --> F[Criar gráficos e figuras]
  E --> G[Salvar modelo ou previsões]
  F --> H[Salvar figura ou relatório]
```

<a id="pt-configuracao"></a>
### 🚀 Pré-requisitos, Instalação & Configuração

<details>
<summary><strong>Configuração local</strong></summary>

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
pytest
```

</details>

<details>
<summary><strong>Variáveis de ambiente principais</strong></summary>

| Variável | Finalidade |
| --- | --- |
| `APP_ENV` | Ambiente da aplicação, como `development` ou `production`. |
| `LOG_LEVEL` | Verbosidade dos logs. |
| `LOG_FILE` | Caminho opcional para arquivo de log. |
| `DATABASE_URL` | String de conexão compatível com SQLAlchemy. |
| `API_BASE_URL` / `API_KEY` / `API_TIMEOUT_SECONDS` | Configurações de fonte externa, quando necessário. |
| `DATA_RAW_DIR` / `DATA_INTERIM_DIR` / `DATA_PROCESSED_DIR` | Estrutura de pastas para estágios de dados. |
| `REPORTS_DIR` | Pasta de saída para relatórios gerados. |
| `RANDOM_SEED` | Semente para reprodutibilidade. |
| `STREAMLIT_SERVER_PORT` | Porta local do Streamlit, quando usado. |

</details>

<a id="pt-uso"></a>
### 💻 Uso, Comandos & Exemplos

```bash
python -m DataForge info
python -m DataForge etl origem.csv destino.parquet
data-science-portfolio
```

<details>
<summary><strong>Exemplo em Python</strong></summary>

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True)
run_etl_pipeline("dados.csv", "dados_limpos.parquet")
```

</details>

O repositório também inclui `AUDIT_REPORT.md` e `CHANGELOG.md` como contexto histórico.

<a id="pt-testes"></a>
### 🧪 Testes e Qualidade

```bash
pytest
```

`pytest` é a verificação principal deste repositório. Não há workflow de CI separado commitado na árvore que eu inspecionei.

<a id="pt-seguranca"></a>
### 🛡️ Segurança & Limitações

> [!WARNING]
> `save_model` usa `pickle`, então carregar artefatos de fonte não confiável é inseguro.

- A exportação de imagens do Plotly depende do mecanismo de renderização disponível na máquina.
- Algumas dependências declaradas, como Streamlit, XGBoost, Requests e BeautifulSoup, são opções de biblioteca e não uma superfície de produto pronta.
- O projeto está em nível alfa e não declara uma análise de negócio entregue para cliente.

<a id="pt-licenca"></a>
### 📄 Licença

Licença MIT (`LICENSE`).

[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)
