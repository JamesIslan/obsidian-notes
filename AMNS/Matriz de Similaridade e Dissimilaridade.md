# Introdução
Uma matriz de similaridade e dissimilaridade representa o grau de similaridade e dissimilaridade entre cada par de objetos presente no conjunto de dados.

# Matriz $S_{n \times n}$
Nessa matriz, cada elemento $s_{ij}$ representa a similaridade/dissimilaridade entre objetos $x_i$ e $x_j$.
![[image-22.png|316x144]]

- - - 
# Matriz de Similaridade
A matriz de similaridade mede o quanto dois objetos são parecidos. Sendo assim, quanto mais parecidos eles forem, maior será o valor do item correspondente na matriz.
Geralmente, o valor do item na matriz de similaridade estará entre o intervalo $[0,1]$.
## Métrica de Similaridade
As medidas de distância que possuem as seguintes propriedades são consideradas **métricas de similaridade**:
### Desigualdade Triangular
$$
\large s(x_i, x_j)s(x_j, x_k) \leq [s(x_i, x_j) + s(x_j, x_k)]s(x_i x_k)
$$

### Reflexividade
$$
\large s(x_i, x_j) = 1\text{, se, e somente se, }x_i =  x_j
$$
> [!note]
> Duas medidas comuns para avaliar similaridade entre atributos quantitativos é a [[Similaridade do Cosseno]] e a [[Correlação de Pearson]]

- - - 
# Matriz de Dissimilaridade
A matriz de dissimilaridade mede o quanto dois objetos são parecidos. Sendo assim, quanto mais diferentes eles forem, maior será o valor do item correspondente na matriz.
Geralmente, o valor do item na matriz de dissimilaridade estará entre o intervalo $[0, X]$.
## Métrica de Dissimilaridade
As medidas de distância que possuem as seguintes propriedades são consideradas **métricas de dissimilaridade**:
### Desigualdade Triangular
$$
\large d(x_i, x_j) \leq d(x_i, x_k) + d(x_k, x_j)
$$
### Reflexividade
$$
\large d(x_i, x_j) = 0\text{, se, e somente se, }x_i =  x_j
$$
