# Introdução
A conectividade é um [[Validação de Agrupamento#Critérios Relativos|critério relativo]] ligado ao conceito de encadeamento, isto é, o grau com que vizinhos são colocados em um mesmo cluster. Seus valores variam no intervalo $[0, \infty]$. Quanto menor é o valor, melhor é a partição de dados.

# Fórmula
$$
\large con(\pi) = \sum_{x_i \in X}\sum^v_{j=1}f(x_i, nn_{ij})
$$
$$
\large f(\mathbf{x_i}, nn_{ij}) = \begin{cases} \frac{1}{j} & \text{se } \mathbf{x_i} \in \mathbf{C_k}, nn_{ij} \notin \mathbf{C_k} \\ 0 & \text{caso contrario} \end{cases}
$$
- $v$ é o número de vizinhos mais próximos
- $nn_{ij}$ é o j-ésimo vizinho mais próximo ao ponto $x_i$
A fórmula da conectividade gera "punições" em casos onde há pontos de clusters distintos que estão na vizinhança um do outro (a vizinhança é definida pelo valor $v$)