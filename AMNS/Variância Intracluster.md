# Introdução
A variância intracluster é um exemplo de [[Validação de Agrupamento#Critérios Relativos|critério relativo]] que mede a compactação dos clusters.
Seus valores variam no intervalo $[0, \infty]$. Quanto menor o valor da variância intracluster, melhor é a partição de dados.
# Fórmula
$$
\large var(\pi) = \sqrt{\frac{1}{n}\sum_{c_k \in \pi}\sum_{x_i \in c_k}d(x_i, \overline{x}^{(k)})}
$$
- $\pi$ é o conjunto de dados
- $n$ é a quantidade de pontos presentes no conjunto de dados $\pi$
- $\overline{x}^{(k)}$ é o centróide do k-ésimo cluster
- $c_k$ é o k-ésimo cluster
- $x_i$ é o i-ésimo termo do cluster $c_k$