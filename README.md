# DataForge

Pacote Python 0.1.0 para eu praticar limpeza de tabela, um ETL simples e um modelo de scikit-learn.

**Status:** em desenvolvimento, alfa (`Development Status :: 3 - Alpha` no `pyproject.toml`).  
**Quem faz:** Yohan Vallier, desenvolvedor full stack iniciante (front-end e back-end). O código foi escrito com o Cursor.  
**Cliente:** nenhum. Não há análise entregue para uma empresa nem métrica de negócio para citar.

É a segunda peça da frente principal, junto com [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline). AutomatedDataPipeline resolve um problema fechado (planilha de filial). DataForge é a caixa de funções genéricas que eu estou aprendendo a importar.

## O que existe no pacote

| Módulo | Funções públicas |
| --- | --- |
| `DataForge.core.data_handling` | `load_csv`, `load_parquet`, `save_dataframe`, `clean_dataframe`, `split_features_target`, `train_test_split_df` |
| `DataForge.core.modeling` | `train_model`, `evaluate_model`, `predict`, `cross_validate_model`, `save_model`, `load_model` |
| `DataForge.services.etl` | `extract`, `transform`, `load`, `run_etl_pipeline` |
| `DataForge.visualization.plots` | `plot_distribution`, `plot_correlation_matrix`, `plot_time_series`, `plot_bar`, `save_figure` |

`train_model` aceita `logistic_regression`, `linear_regression`, `decision_tree`, `random_forest` e `gradient_boosting`, em classificação ou regressão. O ETL de arquivo lê e grava CSV e Parquet. SQL entra só se quem chama passar `source_type="sql"` ou `destination_type="sql"` e uma URL de banco.

Não há, neste repositório, um estudo de vendas, churn ou previsão com dado real. Esses temas apareciam como exemplo de portfólio. Eles não foram feitos.

## Como rodar

Python 3.10 ou mais novo.

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -e ".[dev]"
cp .env.example .env
pytest
```

Comandos que o código realmente expõe:

```bash
python -m DataForge --help
python -m DataForge info
python -m DataForge etl dados.csv dados_limpos.parquet
```

O script de console no `pyproject.toml` se chama `data-science-portfolio` e aponta para a mesma função `main`.

Exemplo curto, alinhado às assinaturas do código:

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True)

run_etl_pipeline("dados.csv", "dados_limpos.parquet")
```

`clean_dataframe` devolve uma cópia. A estratégia de nulos é opcional: `drop`, `mean`, `median`, `zero`, `ffill` ou `bfill`.

Configuração em `config/settings.py`, lida do ambiente. O `.env` não entra no Git.

## Limites

- Versão `0.1.0`. Eu ainda estou aprendendo o que cada função faz.
- Salvar modelo usa `pickle`. Isso é prática de estudo, não um formato que eu recomendaria para outra pessoa sem saber o risco de carregar arquivo desconhecido.
- Gráfico interativo do Plotly em arquivo de imagem depende do motor que o Plotly exigir na máquina. Eu não documentei essa instalação porque ainda não fechei esse caminho.
- Dependências como Streamlit, XGBoost, Requests e BeautifulSoup estão no `pyproject.toml`. Ter a biblioteca instalada não significa que eu já tenha um projeto com ela.

Licença: MIT (`LICENSE`). Histórico em `CHANGELOG.md`. Notas de revisão em `AUDIT_REPORT.md`.

## Onde isto entra no estudo

Eu quero conseguir ler uma tabela, limpar coluna e nome, e devolver um arquivo. O modelo e o gráfico ficam como prática seguinte, dentro da mesma frente de dados. Eu não ofereço modelo preditivo, dashboard nem ciência de dados como serviço.

## Mapa do meu estudo

| Repositório | Função agora |
| --- | --- |
| [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) | Frente principal: juntar planilhas de vendas e estoque em um Excel |
| [DataForge](https://github.com/YohanVallier/DataForge) | Este repositório. Frente principal |
| [BeaconOps](https://github.com/YohanVallier/BeaconOps) | Exploração: verificar se uma API responde |
| [Fábrica n8n de dados](https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science) | Exploração. O JSON publicado não executa |
| [Fábrica n8n full stack](https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory) | Desenho de fluxo multiagente full stack. O JSON publicado não executa |
| [VALLIERFLUX](https://github.com/YohanVallier/VALLIERFLUX) | Site de estudo |
| [freelance_hunter](https://github.com/YohanVallier/freelance_hunter) | Ferramenta pessoal: guardar só o que eu declarar |
| [linux-terminal-vim-setup](https://github.com/YohanVallier/linux-terminal-vim-setup) | Ambiente de terminal para estudar no Ubuntu |

## English summary

Alpha 0.1.0 Python package for study: table cleaning, a small ETL, scikit-learn presets, and plots. Author: Yohan Vallier, a beginner using Cursor. No client analysis is included. CLI: `python -m DataForge info` and `python -m DataForge etl origem.csv destino.parquet`. Details are in Portuguese above.
