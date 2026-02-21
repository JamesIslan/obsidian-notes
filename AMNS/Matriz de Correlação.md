# Introdução
A matriz de correlação é uma medida de espalhamento. Ela elimina o problema da escala de valores dos atributos.
# Fórmula da matriz de correlação
![[image-14.png|423x205]]
onde:
- $s_i$ é o desvio padrão do $i$-ésimo atributo
- $s_j$ é o desvio padrão do $j$-ésimo atributo
# Interpretação da correlação
- $corr(x_i, x_j) \approx 0$
	- Os atributos não possuem relação linear
- $corr(x_i, x_j) > 0$
	- Quando um atributo aumenta, o outro aumenta (diretamente proporcional)
- $corr(x_i, x_j) < 0$
	- Quando um atributo aumenta, o outro diminui (inversamente proporcional)