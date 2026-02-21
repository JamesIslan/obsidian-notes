# Introdução
O índice Davies-Bouldin é uma métrica de [[Validação de Agrupamento#Critérios Relativos|critérios relativos]]. Ele mede a média da similaridade entre cada cluster e o cluster mais parecido com ele. Assim como outras métricas, o Índice Davies-Bouldin mede o quão compactos e separados estão os clusters. Quanto menor o índice, melhor é a qualidade do agrupamento.
# Fórmula
$$
\large DBI = \frac{1}{k}\sum^k_{i=1}max_{j \not=i}R_{ij}
$$
$$
\large R_{ij} = \frac{S_i + S_j}{d(c_i, c_j)}
$$
$$
\large S_i = \frac{1}{|C_i|}\sum_{x \in C_i}d(x, c_i)
$$
- $C_i$ é o iésimo cluster do conjunto de dados
- $S_i$ é a dispersão do i-ésimo cluster
	- Média das somas das distâncias entre os pontos $x$ pertencentes ao cluster $C_i$ e o centróide $c_i$.
- $R_{ij}$ mede a similaridade entre o i-ésimo cluster e o j-ésimo cluster
	- Soma das similaridades dividida pela distância entre os centróides de cada cluster
# Vantagens e desvantagens
- Vantagens
	- Considera tanto a dispersão dos clusters (atributo interno), quanto a separação entre eles (atributo externo)
		- Similar ao que faz o [[Índice Dunn]]
	- Score único que resume a qualidade de toda a partição de dados
- Desvantagens
	- É sensível a clusters de diferentes tamanhos e densidades
		- Se um cluster é naturalmente pouco denso, Isso irá aumentar seu $S_i$, que por sua vez causará um aumento no $R_{ij}$, fazendo parecer que os cluster são mais semelhantes do que realmente são.
	- Pode favorecer soluções com mais clusters do que o ideal
		- Pois, dado um mesmo conjunto de dados, se tivermos cada cluster com uma quantidade menor de pontos, isso pode fazer com que o $S_i$ de cada cluster diminua, causando uma diminuição no $R_{ij}$ que pode dar a impressão de que se trata de uma boa solução, quando na verdade é apenas uma quantidade alta de clusters.