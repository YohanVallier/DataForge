# DataForge

Kit Python para a etapa que vem antes da análise: ler, limpar, transformar e treinar modelo em cima de dados tabulares.

Quando a planilha chega com nome de coluna trocado, valor em formato brasileiro, nulo espalhado e arquivo em três formatos diferentes, o trabalho de deixar a base utilizável é maior que a análise em si. Este pacote agrupa essas funções.

## O que já funciona hoje

- Leitura e gravação em CSV e Parquet (`load_csv`, `load_parquet`, `save_dataframe`).
- Limpeza de tabela (`clean_dataframe`): remove duplicata e trata nulo por `drop`, `mean`, `median`, `zero`, `ffill` ou `bfill`.
- Separação de atributos e alvo (`split_features_target`, `train_test_split_df`).
- Pipeline de ETL (`extract`, `transform`, `load`, `run_etl_pipeline`), com origem e destino em arquivo ou SQL.
- Quatro famílias de modelo por tarefa, de classificação ou regressão (`logistic_regression`/`linear_regression`, `decision_tree`, `random_forest`, `gradient_boosting`), com `train_model`, `evaluate_model`, `predict`, `cross_validate_model`, `save_model` e `load_model`.
- Gráficos de distribuição, correlação, série temporal e barra (`plot_distribution`, `plot_correlation_matrix`, `plot_time_series`, `plot_bar`, `save_figure`).
- CLI: `python -m DataForge info`, `python -m DataForge etl origem.csv destino.parquet`, além do console script `data-science-portfolio`.

## Stack

Python, pandas, scikit-learn, SQLAlchemy, matplotlib, seaborn, plotly e pytest.

## Como rodar

```bash
git clone https://github.com/YohanVallier/DataForge.git
cd DataForge
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
pytest
```

Exemplo de uso direto:

```python
from DataForge.core.data_handling import load_csv, clean_dataframe
from DataForge.services.etl import run_etl_pipeline

df = load_csv("dados.csv")
limpo = clean_dataframe(df, drop_duplicates=True)

run_etl_pipeline("dados.csv", "dados_limpos.parquet")
```

## Como isso se aplica ao seu caso

| Se o seu caso é | O que usar |
| --- | --- |
| Juntar exportações com cabeçalho diferente | `clean_dataframe` com a normalização de coluna |
| Levar o dado de CSV para um formato mais leve | `run_etl_pipeline` com destino em Parquet |
| Medir o efeito de uma variável antes de agir | `train_model` com validação cruzada |
| Entregar um gráfico para apresentação | `plot_*` com `save_figure` |

O que está no pacote é a infraestrutura. A análise de negócio — qual pergunta fazer, quais variáveis entram, qual decisão o resultado apoia — é escopo combinado à parte.

## Limites e estado atual

- Projeto demonstrável em desenvolvimento, versão `0.1.0` alfa (`Development Status :: 3 - Alpha`).
- Sem cliente real até o momento e sem métrica de negócio para citar; não há análise entregue a uma empresa.
- Não há estudo de vendas, churn ou previsão com dado real neste repositório.
- `save_model` usa `pickle`; carregar arquivo de origem desconhecida tem risco e não é o formato que eu recomendo repassar.
- Gráfico interativo do Plotly salvo como imagem depende do motor exigido pela versão do Plotly na máquina.
- Bibliotecas como Streamlit, XGBoost, Requests e BeautifulSoup aparecem como dependência declarada, não como projeto pronto: ter a biblioteca instalada não significa que exista um fluxo entregue com ela.

## Contato

- E-mail: yohanvallier01@gmail.com
- WhatsApp: https://wa.me/5521965156704
- LinkedIn: https://www.linkedin.com/in/yohan-vallier-895a342b7
- Site: https://yohanvallier.github.io/VALLIERFLUX/

Licença: MIT (`LICENSE`). Histórico em `CHANGELOG.md`. Notas de revisão em `AUDIT_REPORT.md`.
