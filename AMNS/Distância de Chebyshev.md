# Introdução
A distância de Chebyshev é um método para calcular a distância entre dois pontos. Ela considera o componente espacial cuja diferença absoluta máxima entre dois pontos seja a maior possível.
Em Data Science (especialmente em classificação de imagens ou grids), usamos isso quando queremos saber a [[Matriz de Similaridade e Dissimilaridade#Matriz de Dissimilaridade|dissimilaridade]] baseada apenas no **pior caso** (a dimensão onde os objetos são mais diferentes), ignorando todas as outras dimensões onde a diferença é menor.
Sua fórmula é obtida através da [[Distância de Minkowski]] com $p = \infty$.

# Fórmula
$$
\large d(X,Y) = max|x_i - y_i|
$$