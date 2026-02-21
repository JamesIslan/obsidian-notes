# Introdução
O k-means é um algoritmo de agrupamento do tipo [[Agrupamento Particional|particional]].
- - - 
# Medida de Distorção
A medida de distorção / função objetivo / inércia / WGSS $J$ mede a soma das distâncias quadráticas entre pontos e seus centróides. Dessa forma, valores mais elevados de $J$ normalmente indicam clusters com pontos mais dispersos. 
$$
\large J(\{\mu\}, \{r\}) = \sum^N_{n=1}\sum^K_{k=1}r_{nk}||x_n - \mu_k||^2
$$
$$
r_{nk} =
\begin{cases}
  1, & \text{se } k = \operatorname*{argmin}\limits_{j} \| \boldsymbol{x}_n - \boldsymbol{\mu}_j \|^2 \\
  0, & \text{caso contrário}
\end{cases}
$$
- $\{\mu\}$ representa o conjunto de todos os centróides
- $N$ é o número de amostras do conjunto de dados
- $K$ é o número de clusters
- $n$ é uma amostra específica da iteração
- $k$ é um cluster específico da iteração
- $r_{nk}$ é uma variável indicadora binária
	- 1 se o ponto $n$ pertencer ao cluster $k$
	- 0 se o ponto $n$ não pertencer ao cluster $k$
Para cada somatório externo (de $n$ até $N$), haverá apenas um valor no somatório interno (de $k$ até $K$) tal que esse valor será diferente de 0. O motivo disso é que, dado um ponto qualquer, esse ponto estará vinculado a apenas um cluster. Sendo assim, o valor $r_{nk}$ só será verdadeiro para um caso. Na prática, o somatório está somando um termo diferente de 0 com vários outros termos iguais a 0. A função do somatório interno é a de iteração.

> [!tip]
> O objetivo do k-means é sempre encontrar clusters de forma a minimizar essa medida de distorção $J$.

- - - 
# Algoritmo

## Inicialização
Na inicialização do k-means, os $k$ centros são escolhidos aleatoriamente.
## Passo 1
No passo 1, cada objeto é atribuído ao grupo associado com o centro mais próximo
$$
\large x_n \in C_k \iff k = arg_jmin||x_n - \mu_j||^2
$$
onde $\mu_j$ representa o centróide (ponto médio do cluster)
## Passo 2
Os centróides dos grupos são atualiados, através da média aritmética dos pontos que o compõem
$$
\large \mu_k = \frac{1}{|C_k|}\sum_{x \in C_k}x
$$
onde $x$ é um vetor pertencente ao conjunto (cluster) $C_k$

> [!note]
Convergência: repetir passo 1 e passo 2 até que não haja mudança nos centros

- - - 
# Limitações

## Mínimos locais
A medida de distorção $j$ do k-means não é convexa. Isso significa que a otimização não garante convergência a um valor mínimo global. Em certos casos, a medida de distorção pode ficar "presa" a um valor e não conseguir abaixá-lo mais, fazendo o algoritmo pensar se tratar do menor valor possível, quando na verdade não é.
A melhor estratégia para lidar com esse problema é rodar o k-means várias vezes. Desta forma, cada vez que o algoritmo é rodado, um mínimo local é encontrado. Sendo rodado várias vezes, é possível pegar o menor valor de $j$ em todas as iterações, aproximando-se mais do valor mínimo global.
![[image-32.png|247x342]]