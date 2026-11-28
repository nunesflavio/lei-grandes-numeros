# Lei dos Grandes Números — Simulação de Moedas e Roleta

Exercício desenvolvido em aula do curso de **Análise de dados em Python** para demonstrar conceitos iniciais de probabilidade e a **Lei dos Grandes Números** por meio de simulações em Python: o lançamento de uma moeda justa (*cara* ou *coroa*) e o giro de uma roleta (*verde*, *vermelho* e *preto*).

## Objetivo

Simular experimentos aleatórios com diferentes quantidades de repetições (`k`) para observar como as frequências relativas se comportam em amostras pequenas (com maior variabilidade em relação ao esperado) e como tendem a se estabilizar próximas às probabilidades teóricas à medida que o número de jogadas aumenta.

## Notebooks do projeto

### 1. Lançamento de Moedas — [`notebook/relatorio.ipynb`](notebook/relatorio.ipynb)

Simula o lançamento de uma moeda justa com probabilidade teórica de **50%** para cada face e executa as seguintes etapas:

1. **Importação das bibliotecas**: carrega `pandas`, `seaborn` e o módulo padrão `random` (como `rnd`).
2. **Definição do espaço amostral**: cria a lista `moeda = ["cara", "coroa"]`.
3. **Simulação dos lançamentos**: sorteia `k` jogadas aleatórias com `rnd.choices(moeda, k=10)`.
4. **Cálculo das porcentagens**: contabiliza a proporção de ocorrências de `"cara"` e `"coroa"` no total de jogadas.
5. **Visualização gráfica**: gera um gráfico de barras com `sns.barplot` exibindo a porcentagem obtida para cada face da moeda.

### 2. Simulação de Roleta — [`notebook/roleta.ipynb`](notebook/roleta.ipynb)

Simula uma roleta europeia com 37 posições (1 casa verde, 18 vermelhas e 18 pretas) — cujas probabilidades teóricas são aproximadamente **2,70%** para verde (`1/37`), **48,65%** para vermelho (`18/37`) e **48,65%** para preto (`18/37`) — executando as seguintes etapas:

1. **Importação das bibliotecas**: carrega `seaborn` e o módulo padrão `random`.
2. **Definição do espaço amostral**: cria a lista `roleta = ["verde"] + ["vermelho"] * 18 + ["preto"] * 18`.
3. **Simulação dos giros**: sorteia `k` jogadas aleatórias com `random.choices(roleta, k=1000)`.
4. **Cálculo das porcentagens**: calcula e exibe a porcentagem de ocorrências de `"verde"`, `"vermelho"` e `"preto"` no total de jogadas.
5. **Visualização gráfica**: gera um gráfico de barras com `sns.barplot` comparando a distribuição percentual das três cores.

> **Dica de experimentação:** altere o parâmetro `k` em `choices(..., k=...)` nos notebooks para valores menores ou maiores (como `10`, `100`, `1000` ou `100000`) e execute as células novamente para observar a convergência das frequências relativas para as probabilidades teóricas.

## Estrutura do projeto

```text
grandes-numeros/
├── data/
├── notebook/
│   ├── relatorio.ipynb
│   └── roleta.ipynb
├── src/
│   └── grandes_numeros/
├── tests/
├── poetry.lock
├── pyproject.toml
└── README.md
```

## Tecnologias utilizadas

- **Python** (`>= 3.14`)
- **Poetry** (gerenciamento de dependências e ambiente)
- **pandas** (`>= 3.1.1`)
- **seaborn** (`>= 0.13.2`)
- **ipykernel** (`>= 7.4.0`)

## Como executar

1. Clone este repositório e acesse a pasta do projeto:

   ```bash
   git clone <url-do-repositorio>
   cd grandes-numeros
   ```

2. Instale as dependências com o Poetry:

   ```bash
   poetry install
   ```

3. Abra `notebook/relatorio.ipynb` ou `notebook/roleta.ipynb` no PyCharm, VS Code ou Jupyter e selecione o ambiente virtual criado pelo Poetry para executar as células.

## Autor

- **nunesflavio** (`pnunesflavio@gmail.com`)
