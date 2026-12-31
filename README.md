# O que move a bilheteria de um filme?

Análise exploratória de correlação com filmes lançados entre 1980 e 2020, para entender quais características estão mais associadas à receita bruta.

## Principais resultados

- **Orçamento é a variável mais associada à receita**, com correlação de Pearson de 0,74.
- **Número de votos no IMDb vem em seguida** (0,61), enquanto a nota média tem relação fraca (0,22). Ser bem avaliado não significa, necessariamente, arrecadar mais.
- **A receita varia muito entre empresas.** Entre as que têm 30 filmes ou mais, a mediana vai de cerca de 14 a 191 milhões. As que mais arrecadam também tendem a ter orçamentos maiores, então a análise não separa os dois efeitos.

![Gráfico de dispersão entre orçamento e receita bruta, com linha de tendência crescente](images/orcamento_x_receita.png)

![Gráfico de barras da receita mediana por empresa, liderado pela Walt Disney Pictures](images/receita_por_empresa.png)

## Dados

[Movie Industry, de Daniel Grijalva (Kaggle)](https://www.kaggle.com/datasets/danielgrijalvas/movies): 7.668 filmes e 15 colunas, como orçamento, receita, gênero, nota e empresa produtora.

O arquivo já está no repositório, em `data/movies.csv`.

## Etapas

1. **Limpeza:** remoção dos filmes sem orçamento ou receita (restam 5.436), conversão de tipos e extração do ano de lançamento.
2. **Orçamento x receita:** gráfico de dispersão e linha de tendência.
3. **Correlação:** matriz de Pearson entre as variáveis numéricas.
4. **Empresas:** comparação pela receita mediana.

A análise completa está em [analise.ipynb](analise.ipynb).

## Como rodar

Testado com Python 3.15.

```bash
git clone https://github.com/drini11/movies-correlation.git
cd movies-correlation
pip install -r requirements.txt
jupyter lab analise.ipynb
```

## Limitações

- Correlação não implica causalidade.
- Os valores não foram corrigidos pela inflação.
- `gross` mede receita, não lucro.

## Próximos passos

- Comparar Pearson com Spearman, menos sensível a outliers
- Calcular lucro e retorno sobre o investimento (ROI)
- Corrigir os valores pela inflação
