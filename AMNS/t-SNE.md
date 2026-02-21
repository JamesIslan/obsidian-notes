# Introdução
O t-SNE é um método de [[Redução de Dimensionalidade]]. Ele foi criado pensando em conjuntos de dados que possuem altas dimensões, com diversas features. Em casos assim, os dados são difíceis de visualizar e interpretar diretamente. No entanto, métodos lineares como o PCA não são capazes de capturar estruturas não lineares complexas. 
> [!note]
> O t-SNE se funda na premissa de que se dois pontos são vizinhos em um espaço de dados de alta dimensionalidade, então eles devem continuar vizinhos em um espaço de baixa dimensionalidade.

- - - 
# Funcionamento
**O t-SNE converte distâncias entre pontos em probabilidades de similaridade**. A similaridade entre dois pontos é medida através da proximidade entre os pontos.
A partir daí, o algoritmo cria duas distribuições de probabilidades, sendo uma no espaço original ($P$) e uma no espaço reduzido ($Q$). A otimização do t-SNE busca minimizar a diferença entre essas duas distribuições. Desta forma, assegura-se que pares de pontos que são vizinhos no espaço de grande dimensionalidade também serão vizinhos em um espaço de baixa dimensionalidade.
![[image-43.png|Esquema de funcionamento do t-SNE]]
> [!note]
> Como a distribuição é modelada através de uma [[Distribuição gaussiana]], e a distribuição gaussiana funciona em torno de uma média. Utiliza-se o ponto de referência do cálculo como média.

## Distribuição em alta dimensionalidade
No espaço de alta dimensionalidade, a similaridade entre um par de pontos é modelada através de uma distribuição gaussiana, onde cada ponto define uma distribuição de probabilidades sobre seus vizinhos. Desta forma, dados dois pontos $x_i$ e $x_j$, a probabilidade de $x_j$ ser vizinho de $x_i$ será alta se a distância entre eles for pequena (inversamente proporcional).
O resultado do cálculo será uma matriz de afinidades $P$ que representa as relações locais entre todos os pontos.
## Primeira fórmula (probabilidade condicional)
A fórmula da probabilidade condicional define como um determinado ponto no conjunto de dados escolhe seus vizinhos em um espaço multidimensional.
O termo $p_{j|i}$ representa a chance do ponto $i$ escolher o ponto $j$ como vizinho próximo. Pode ser lido como: "probabilidade de $j$ dado $i$".
$$
\large p_{j|i} = \frac{\exp(-\|x_i - x_j\|^2 / 2\sigma_i^2)}{\sum_{k \neq i} \exp(-\|x_i - x_k\|^2 / 2\sigma_i^2)}
$$
- $||x_i - x_j||^2$ representa a distância euclidiana ao quadrado entre os pontos $x_i$ e $x_j$. Se a distância deles aumenta, a afinidade deve diminuir.
	- O sinal negativo que acompanha a distância euclidiana é para ajustar a relação de proporcionalidade inversa entre distância e afinidade, uma vez que a afinidade deve diminuir com o aumento da distância.
- A utilização da função exponencial se dá pelo fato de que ela garante um resultado sempre positivo, o que é desejável em se tratando de probabilidades. Além disso, é também desejável que a afinidade decaia em direção ao zero de forma exponencial, priorizando pontos mais próximos e penalizando pontos afastados.
- $\sigma_i$ é o raio de visão do ponto $x_i$. Se o valor de $\sigma_i$ é grande, então o ponto $x_i$ enxerga vizinhos distantes. Do contrário, se $\sigma_i$ for muito pequeno, o ponto $x_i$ vai acabar enxergando apenas os pontos que estão colados nele
	- Estatisticamente, $\sigma_i$ é o desvio padrão
	- Utilizamos o $\sigma^i$ elevado ao quadrado para corrigir a unidade de medida
	- O $\sigma_i$ é ajustado automaticamente para cada ponto $x_i$, visando que a [[Entropia]] da distribuição $P_i$ tenha um valor alvo.
		- Esse valor é definido pela [[Perplexidade]]
- O denominador soma as probabilidades condicionais entre $x_i$ e todos os outros pontos $x_k$ do conjunto de dados. Essa operação visa normalizar o resultado final, ou seja, colocar a probabilidade em um intervalo entre 0 e 1.
## Segunda fórmula (probabilidade conjunta simetrizada)
No t-SNE, a relação de vizinhança pode não ser simétrica. Por exemplo, o ponto $x_i$ pode estar numa região pouco densa e considerar $x_j$ um ponto vizinho. Mas $x_j$ pode estar numa região de alta densidade e acabar não considerando $x_i$ um ponto vizinho. Dessa forma, precisamos de uma nova fórmula pra explicar a "conexão geral" entre esses pontos.
$$
\large p_{ij} = \frac{p_{i|j} + p_{j|i}}{2n}
$$
Somamos as afinidades de cada ponto com o outro para garantir a reciprocidade da relação. Precisamos dividir esse valor por $2n$, onde $n$ é a quantidade de pontos do dataset. Fazemos isso para identificar a importância da relação entre os pontos $x_i$ e $x_j$ em meio a todas as relações existentes no dataset inteiro. Precisamos dividir por $2n$ ao invés de dividir apenas por $n$ justamente pelo fato de a relação não ser simétrica.

# Distribuição em baixa dimensionalidade
No espaço de baixa dimensão, o t-SNE também define uma distribuição de similaridade semelhante àquela em alta dimensão. 

# Escolha de variância no t-SNE
Sabendo que cada ponto $x_i$ possui sua própria variância $\sigma_i$ que controla o "alcance" da vizinhança, o valor de $\sigma_i$ não é definido explicitamente. Na verdade, ele é ajustado automaticamente com base em outra variável: a [[Perplexidade]], que indica o número efetivo de vizinhos de $x_i$. O algoritmo do t-SNE realiza uma busca binária de variância $\sigma_i$ até atingir a entropia desejada.
> [!note]
> Simplificando um pouco, é como se o nosso algoritmo fosse se ajustando até atingir a quantidade de vizinhos que designamos através da perplexidade.