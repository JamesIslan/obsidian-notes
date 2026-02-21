# Introdução
Em estatística e aprendizado de máquina, a perplexidade é uma métrica utilizada para avaliar o quão bem um modelo probabilístico prevê uma amostra. A perplexidade mede a "incerteza" do modelo. Dessa forma, quando menor for a perplexidade, mais confiante e preciso o modelo é nas suas previsões (inversamente proporcional). 
A perplexidade é um valor que indica o número efetivo de vizinhos que um ponto $x_i$ deve ter.
> [!note]
> A perplexidade e a [[Entropia]] são conceitos diretamente relacionados, pois ambos estão relacionados com a incerteza de um modelo probabilístico.

![[src/image-20.png|Agrupamentos com diferentes níveis de perplexidade]]
# Fórmula
A fórmula da perplexidade converte a [[Entropia#Fórmula|entropia]] (dada em bits) em um número efetivo de vizinhos. Ou seja, se a perplexidade é definida como 30, o algoritmo ajustará a variância $\sigma_i$ do conjunto de dados para cada ponto até que a vizinhança pareça ter o tamanho de 30 pontos
$$
\large \text{Perplexity}(P_i) = 2^{H(P_i)}
$$

> [!note]
> Na prática, em muitos casos a perplexidade não coincide com o número de pontos da vizinhança pois a distribuição não é uniforme. Em um cenário real, é como se estivessemos falando ao algoritmo: "Ajuste o valor de $\sigma_i$​ (o raio de busca) de modo que a 'quantidade de informação' ou 'incerteza' da minha vizinhança seja equivalente à incerteza de ter 30 vizinhos uniformes".