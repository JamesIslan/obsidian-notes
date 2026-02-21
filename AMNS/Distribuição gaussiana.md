# Introdução
A distribuição gaussiana, também chamada de distribuição normal, é um tipo de distribuição que modela variáveis contínuas em torno de uma média. A distribuição gaussiana é a mais usada em estatística e aprendizado de máquina.
Ela é caracterizada por dois parâmetros:
- Média
	- A média dita a posição central do gráfico
- Variância
	- A variância descreve o espalhamento dos dados ao redor da média

![[src/image-17.png|Distribuições gaussianas|343x216]]
# Função densidade de probabilidade (PDF)
$$
\large p(x) = \frac{1}{\sqrt{2\pi\sigma²}}exp(-\frac{(x-\mu)^2}{2\sigma^2})
$$

- $p(x)$ é a densidade de probabilidade no ponto $x$. Ela diz o quão provável é encontrar um valor próximo a $x$
	- Se o valor de $x$ está perto da média, então a ocorrência de $x$ no conjunto de dados é alta. Sendo assim, a densidade $p(x)$ também é alta.
- $\mu$ é a média da distribuição. O valor da média é um dos principais fatores para definir uma distribuição gaussiana, pois nela os valores se concentram principalmente ao redor da média.
- $\sigma^2$ é a variância do conjunto de dados. Juntamente com a média, a variância é um dos termos que define o formato da distribuição gaussiana. Ela determina o espalhamento dos dados ao redor da média. Graficamente, isso reflete na largura do pico da distribuição gaussiana.
	- $exp(...)$ é a função exponencial. Ela é a responsável por fazer a curva cair rapidamente conforme nos afastamos da média $\mu$.
