# Introdução
	A distância de Minkowski é uma fórmula matemática utilizada para encontrar a distância entre dois pontos em um espaço. O principal componente dessa distância é o parâmetro $p$, de modo que valores diferentes alteram o comportamento da fórmula.

# Fórmula Geral
A fórmula geral da distância de Minkowski é: 
$$
\large d(X, Y) = \sqrt[p]{\sum^d_{i=1}|x_i-y_i|^p}
$$
onde $d$ representa o número de dimensões do conjunto de dados.
## Relações de Fórmula
- Se $p = 1$
	- A fórmula vira [[Distância de Manhattan]]
- Se $p = 2$
	- A fórmula vira [[Distância Euclidiana]]
- Se $p \rightarrow \infty$
	- A fórmula vira [[Distância de Chebyshev]]
![[image-26.png|Métricas de Minkowski]]
## Características da fórmula
Menores valores de $p$ geralmente refletem em estimativas mais robustas, isto é, menos sensíveis a outliers, uma vez que as distâncias não serão elevadas a grandes expoentes.