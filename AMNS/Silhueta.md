# Introdução
A silhueta é uma métrica de [[Validação de Agrupamento#Critérios Relativos|critérios relativos]]. Ela se baseia na proximidade entre objetos de um cluster e a distância deles ao cluster mais próximo. Sendo assim, a silhueta avalia a adequação de um objeto ao seu cluster. Os valores possíveis estão em um intervalo $[-1, 1]$, sendo que quanto maior for o valor (mais perto de um), melhor é a qualidade do agrupamento.
- - - 
# Fórmula
Dado um ponto $x_i$, se a silhueta desse objeto for próxima de 1, então esse ponto está bem situado dentro do seu cluster. Do contrário, se o valor da silhueta estiver próxima de -1, então é um sinal de que o objeto deveria estar em outro cluster.
A medida de silhueta combina duas medidas principais:
## Coesão ($a(x_i)$)
A coesão de $x_i$ é a média do ponto $x_i$ a todos os objetos de seu cluster ($x_i \in C_i$).
$$
\large a(x_i) = \frac{1}{|C_i|-1}\sum_{x_j \in C_i}d(x_i, x_j)
$$
> [!tip]
> Estamos utilizando o denominador $|C_i|-1$ pois estamos retirando o próprio ponto $x_i$, já que não faz sentido calcular a distância entre um ponto e ele mesmo.

## Separação ($b(x_i)$)
A separação de $x_i$ é a menor distância de $x_i$ em relação aos demais clusters.
$$
\large b(x_i) = min_{C_j \not= C_i}\left[ \frac{1}{|C_j|}\sum_{x_k \in C_j}d(x_i, x_k) \right]
$$

## Silhueta ($sil(x_i)$)
A fórmula da silhueta de $x_i$ será dada pela diferença entre a coesão e a separação do ponto $x_i$, dividido pelo valor máximo entre eles.
$$
\large sil(x_i) = \frac{b(x_i) - a(x_i)}{max(a(x_i), b(x_i))}
$$

> [!tip]
> O fato de estarmos dividindo pelo valor máximo entre coesão e separação é o que nos dá um intervalo $[-1, 1]$

- - - 
# Interpretação do resultado
A partir do coeficiente obtido no cálculo da silhueta, é possível fazer diferentes interpretações sobre o conjunto de dados trabalhado.
- $SC \leq 0.25$
	- Não foi encontrada uma estrutura adequada
- $0.26 \leq SC \leq 0.5$
	- A estrutura foi encontrada mas é fraca
- $0.5 \leq SC \leq 0.7$
	- A estrutura foi encontrada e é razoavelmente estável
- $0.7 \leq SC \leq 1.0$
	- A estrutura foi encontrada e é forte.

- - - 
# Vantagens e desvantagens
- Vantagens
	- É bom para a identificação de clusters compactos e bem separados
		- Ou seja, cluster que se aproximem de um formato esférico.
	- Fornece informação ponto a ponto sobre a qualidade do cluster
	- Auxilia na escolha do número de clusters no k-means
- Desvantagens
	- Custo computacional bastante elevado
		- Na ordem de $O(n^2)$ em grandes conjuntos de dados
	- Sensível a clusters com formas não convexas ou densidades distintas