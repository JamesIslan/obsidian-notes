# Introdução
O índice Calinski-Harabasz é uma métrica de [[Validação de Agrupamento#Critérios Relativos|critérios relativos]]. Ele considera tanto a dispersão entre os clusters quanto a dispersão interna. Quanto maior o valor, melhor é a partição.

# Fórmula
## Dispersão intracluster
A soma das somas das variações de cada cluster ao quadrado
$$
\large WGSS = \sum^k_{i=1}\sum_{x_j \in C_i}||x_j - \overline{x}^{(i)}||^2
$$
- $\overline{x}^{(i)}$ é o centróide do i-ésimo cluster

## Dispersão entre clusters 
$$
\large BGSS = \sum^k_{i=1}|C_i|||\overline{x}^{(i)} - \overline{x}||^2 
$$
- $\overline{x}$ é o centróide do conjunto inteiro de dados (centróide global)
## Índice CH
$$
\Large \frac{\frac{BGSS}{k-1}}{\frac{WGSS}{N-k}}
$$
- $N$ é a quantidade total de pontos do conjunto de dados
- $k$ é a quantidade total de clusters do conjunto de dados
> [!tip]
O BGSS é dividido por $k-1$ para tirar uma espécie de média de todos os clusters