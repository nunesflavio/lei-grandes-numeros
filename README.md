# Lei dos Grandes Números — Simulação de Lançamento de Moedas

Exercício desenvolvido em aula do curso de **Análise de dados em Python** para demonstrar conceitos iniciais de probabilidade e a **Lei dos Grandes Números** por meio da simulação de lançamentos de uma moeda justa (*cara* ou *coroa*) em Python.

## Objetivo

Simular experimentos aleatórios com diferentes quantidades de lançamentos (`k`) para observar como as frequências relativas de **cara** e **coroa** se comportam em amostras pequenas (ex.: `k = 6`, onde o resultado pode desviar bastante dos 50% esperados) e como tendem a se estabilizar próximas à probabilidade teórica de 50% à medida que o número de repetições aumenta.

## O que o notebook faz

O experimento está implementado em [`notebook/relatorio.ipynb`](notebook/relatorio.ipynb) e executa as seguintes etapas:

1. **Importação das bibliotecas**: carrega `pandas`, `seaborn` e o módulo padrão `random`.
2. **Definição do espaço amostral**: cria a lista `moeda = ["cara", "coroa"]`.
3. **Simulação dos lançamentos**: sorteia `k` jogadas aleatórias com `rnd.choices(moeda, k=6)`.
4. **Cálculo das porcentagens**: contabiliza a proporção de ocorrências de `"cara"` e `"coroa"` no total de jogadas.
5. **Visualização gráfica**: gera um gráfico de barras com `sns.barplot` exibindo a porcentagem obtida para cada face da moeda.

> **Dica de experimentação:** altere o parâmetro `k` em `rnd.choices(moeda, k=...)` para valores maiores (como `100`, `1000` ou `10000`) e execute as células novamente para observar a convergência das porcentagens para 50%.

## Estrutura do projeto

```text
grandes-numeros/
├── data/
├── notebook/
│   └── relatorio.ipynb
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

3. Abra o arquivo `notebook/relatorio.ipynb` no PyCharm, VS Code ou Jupyter e selecione o ambiente virtual criado pelo Poetry para executar as células.

## Autor

- **nunesflavio** (`pnunesflavio@gmail.com`)
