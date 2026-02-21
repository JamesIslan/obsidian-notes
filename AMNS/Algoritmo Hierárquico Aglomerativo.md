# Introdução
O agrupamento hierárquico aglomerativo é um tipo de agrupamento hierárquico que considera, inicialmente, cada ponto do conjunto de dados como um cluster separado.
- - -
  
# Visão geral (fluxo)
1. O algoritmo atribui um cluster único a cada ponto do conjunto de dados
2. É calculada a [[Matriz de Proximidade]]
	- Geralmente a matriz contém as distância entre todos os pares de clusters
3. O algoritmo agrupa os dois clusters mais próximos em um novo cluster
4. O algoritmo atualiza a matriz de proximidade, agora considerando a distância do novo cluster
5. O procedimento é repetido até que haja apenas um cluster restante
6. O agrupamento registra a ordem que as mudanças foram feitas, bem como as distâncias de agrupamento.
- - - 
# Métricas de distância
Para calcular a distância entre clusters, nosso algoritmo hierárquico precisa de algum critério, já que não há mais a presença forte dos centróides como no [[K-Means]]. Sendo assim, utiliza-se as chamadas métricas de ligação (linkage metrics).
## Ligação mínima (single linkage)
A ligação mínima (single linkage) entende a distância entre dois clusters como sendo a distância entre os dois pontos mais próximos dos diferentes clusters.
A ligação mínima é indicada para casos onde os clusters possuem formas não elípticas, embora também consiga ser usado em casos onde as formas são elípticas. Pode ser bastante sensível a ruídos e outliers.
> [!note]
> O fato do single linkage ser bom para clusters não esféricos é que, em média, os valores de distância trabalhados são pequenos, similarmente ao que acontece nos algoritmos baseados em densidade, como o [[DBSCAN]], que é muito bom para formatos de cluster encadeados.

![[image-33.png|Exemplo de single linkage]]
## Ligação máxima (complete linkage)
A ligação máxima (complete linkage) entende a distância entre dois clusters como sendo a distância entre os dois pontos mais distantes dos diferentes clusters.
A ligação máxima favorece a criação de clusters compactos e esféricos. Ele é mais robusto contra ruídos do que o simple linkage, e tende a dividir clusters grandes.

![[image-34.png|Exemplo de complete linkage]]
## Ligação média (average linkage)
A ligação média (average linkage) entende a distância entre dois clusters como sendo a distância média entre todos os objetos dos dois clusters.
A ligação média é mais sensível a outliers do que a ligação mínima.

![[image-35.png|Exemplo de average linkage]]

## Ligação ward (ward's linkage)
A ligação ward (ward's linkage) tem como objetivo minimizar o aumento da variância intra-cluster total, isto é, a medida WGSS. Pelo fato de utilizar a variação intra-cluster como métrica comum, ela tende a formar clusters de tamanhos similares. É adequado para dados com clusters esféricos e é sensível a outliers.
![[image-36.png|Exemplo de ward's linkage|387x259]]
### Fórmula da ligação ward
$$
\large d_{ward}(C_1, C_2) = \frac{|C_1||C_2|}{|C_1| + |C_2|}||\mu_1 - \mu_2||^2
$$
onde $\mu_1$ é o centróide do cluster $C_1$ e $\mu_2$ é o centróide do cluster $C_2$.
> [!note]
> A fração no lado esquerdo da equação serve para penalizar clusters grandes demais, o que acaba aumentando drásticamente o valor da variância. Por esse motivo, a ligação ward sempre vai priorizar a junção com clusters menores.