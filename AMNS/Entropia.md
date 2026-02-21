# Introdução
Entropia ($H(p)$) é a quantidade média de [[Informação]] em uma distribuição. A entropia é a medida de incerteza ou da imprevisibilidade média de uma fonte de dados.
Se a distribuição é uniforme, a entropia é alta, pois há alta incerteza. 
Se a distribuição é concentrada em poucos eventos, a entropia é baixa, pois há baixa incerteza.
![[src/image-18.png|Entropia de diferentes conjuntos de dados]]

> [!tip]
> Um exemplo clássico para entender a entropia é um evento de rolagem de dado justo e de dado viciado. Como no dado justo a distribuição é uniforme (as probabilidades são iguais), então a entropia será alta. Do contrário, como o dado viciado possui uma concentração de distribuição em poucos eventos, então a entropia será baixa.

# Fórmula
$$
\large \begin{aligned}
H(p) &= \mathbb{E}_{x \sim p}[I(x)] \\
&= \sum_{x} p(x) I(x) \\
&= \sum_{x} p(x) (-\log p(x)) \\
&= -\sum_{x} p(x) \log p(x)
\end{aligned}
$$
1. Primeiro partimos da premissa que a entropia está relacionada à média ponderada das surpresas dos eventos em um modelo
	- $I(x)$ é a surpresa de um evento $x$ (quantidade de informação carregada pelo evento $x$)
	- $\mathbb{E}_{x \sim p}$ representa a média ponderada de todos os eventos possíveis, levando em conta a frequência de cada evento
2. Depois, destrinchamos essa média utilizando somatório
	- $p(x)$ representa a probabilidade de ocorrência do evento $x$, que está multiplicando a surpresa $I(x)$
	- O somatório faz isso para todos os eventos $x$ e soma tudo
	- OBS: Como a soma das probabilidades $p(x)$ é igual a 1, não precisamos expressar o denominador da média
3. Em seguida, fazemos uma transformação no $I(x)$, aplicando a sua definição matemática
4. Por último, jogamos o sinal negativo para fora do somatório

> [!note]
> Apesar de estritamente relacionadas, a entropia é diferente do conceito de [[Perplexidade]] pois a perplexidade existe em escala linear, enquanto a entropia existe em escala logaritmica (como podemos ver na fórmula acima).

## Entropia de Shannon
A entropia de Shannon é uma variação da fórmula de entropia que representa o nível de 
incerteza do ponto $x_i$ ao escolher seus vizinhos $x_j$.
$$
\large \displaystyle H(P_i​)=−\sum​_{j}\ p_{j|i}\ log_2 p_{j|i}
$$



# Entropia na distribuição gaussiana
Como a [[Distribuição gaussiana]] é uma das distribuições mais frequentes em estatística, é interessante entendermos como a entropia se relaciona com diferentes distribuições gaussianas.
Como a entropia mede a média de informação (surpresa) de uma distribuição, então a entropia aumenta se a quantidade de informação aumenta. No caso da distribuição normal, trata-se daquelas distribuições que possuem uma largura de gráfico maior. Se um gráfico é mais "alargado", significa que suas probabilidades estão mais dispersas e pouco concentradas em um valor ou intervalo de valores. Isso faz com que os eventos se tornem mais incertos, aumentando a quantidade média de informação $I(x)$ e, consequentemente, aumentando a entropia.
![[src/image-19.png|Exemplos de distribuições com alta e baixa entropia]]