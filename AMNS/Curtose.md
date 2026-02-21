# Introdução
A curtose é uma medida de distribuição. Ela mede o achatamento da distribuição de dados.
# Fórmula
$$
\text{curtose}(x) = \frac{\text{momento}_4(x)}{s^4}
$$
onde o $s$ é o desvio padrão do conjunto de dados $x$.
> [!info]
> A divisão por $s^4$ serve para tornar a medida independente de escala.

## Fórmula corrigida
Precisamos fazer uma pequena correção na fórmula da curtose, pois queremos utilizar a distribuição normal como ponto de referência para nossas medições. Sabendo que a curtose da distribuição normal é 3, subtraímos esse valor da fórmula convencional, obtendo a seguinte nova fórmula.
$$
\text{curtose}(x) = \frac{\text{momento}_4(x)}{s^4} - 3
$$
# Interpretação da Obliquidade
- Curtose = 0
	- A distribuição apresenta o mesmo achatamento da distribuição normal
- Curtose < 0
	- A distribuição é mais achatada do que a distribuição normal
- Curtose > 0
	- A distribuição é mais concentrada do que a distribuição normal

![[image-11.png]]