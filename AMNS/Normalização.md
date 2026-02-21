# Introdução
A normalização é um processo de transformar escalas de atributos distintos, obtendo uma nova escala comum.
# Tipos de normalização
## Normalização por amplitude
Essa abordagem de normalização altera a amplitude dos atributos de modo a fazê-los caber em uma escala específica. Os tipos mais comuns são a normalização min-max e a normalização z-score.
### Normalização min-max
A normalização min-max define os valores máximo e mínimo a serem usados para todos os atributos.
$$
\large x' = (MAX - MIN) \frac{x - x_{min}}{x_{max} - x_{min}} + MIN, \qquad x' \in [MIN, MAX]
$$
### Normalização z-score
A normalização z-score define os valores centrais e de espalhamento comuns para todos os atributos. O objetivo é fazer o conjunto de dados ter média 0 e variância/desvio padrão 1.
$$
\large x' = \frac{x - \mu}{\sigma}
$$
onde $\mu$ é a média dos valores originais e $\sigma$ é a variância dos valores originais
## Normalização por distribuição
### Ranqueamento
