# Introdução
A classificação é uma tarefa onde se atribui a uma entrada $x$ um valor categórico $k$, dentro de um conjunto limitado de categorias. A função a ser aprendida pelo modelo de IA é a seguinte:
$$
\large f : \mathbb{R}^{n} \rightarrow \{1, ..., k\} 
$$
Onde o domínio é o espaço n-dimensional onde está situado nosso $x$ e o contradomínio é o conjunto de todas as classes possíveis.
> [!tip]
> Quando falamos em espaço n-dimensional, tente pensar em um banco de dados, com registros e atributos. Como cada atributo compõe uma dimensão que contribui na representação do registro, então o espaço n-dimensional é todo aquele espaço dentro do qual nosso registro estará situado.

A entrada da função $f$ podem ser representações numéricas de características (atributos) que representam $x$.
A saída da função $f$ normalmente será um vetor de probabilidade, que exibirá a probabilidade do registro $x$ pertencer à categoria $k$.
> [!note]
> Uma IA que classifica gatos, cachorros e pássaros, por exemplo, normalmente não afirmará que tal entrada corresponde a um gato ou a um cachorro, mas exibirá a probabilidade relativa a cada um. Naturalmente, aquela classe com maior probabilidade será aquela que a IA apontará. 

![[image.png|294x270]]
