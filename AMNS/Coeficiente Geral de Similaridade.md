# Introdução
O coeficiente geral de similaridade é uma métrica utilizada para medir a proximidade entre objetos de um conjunto de dados heterogêneo, isto é, um conjunto de dados que possui tipos mistos de dados.
# Fórmula
$$
\large s(x_i, x_j) = \frac{\sum^d_{k=1}w_{ijk}s_{ijk}}{\sum^d_{k=1}w_{ijk}}
$$
- $x_i$ e $x_j$ são objetos do conjunto de dados
- $k$ é a variável que está sendo trabalhada
- $s_{ijk}$ representa a contribuição do $k$-ésimo atributo para a similaridade geral
- $w_{ijk}$ é um peso que incide sobre o cálculo (média ponderada)
	- 1 se a comparação para o atributo é válida
	- 0 se a comparação não é válida (se houver dados faltantes) 
