# Introdução
O conceito de cluster é um dos mais primordiais conceitos do aprendizado de máquina. Clusters são agrupamentos de pontos realizados por um algoritmo.

# Definições paralelas de cluster

## Cluster bem separado
Segundo essa definição, um cluster é um conjunto de pontos tal que qualquer ponto presente nesse cluster é mais próximo de qualquer outro ponto do cluster do que de qualquer outro ponto que não pertença ao cluster.

## Cluster baseado em centro
Segundo essa definição, um cluster é um conjunto de pontos tal que qualquer ponto presente nesse cluster é mais próximo do centro do cluster do que ao centro de qualquer outro cluster.
Exemplo de cluster baseado em centros: [[K-Means]]
> [!note]
>Para essa definição, utiliza-se também a noção de centro de um cluster, que é o ponto que corresponde à média aritmética dos pontos do cluster.

## Cluster contínuo ou encadeado
Segundo essa definição, um cluster é um conjunto de pontos tal que qualquer ponto presente nesse cluster é mais próximo (similar) a um ou mais pontos do mesmo cluster do que a qualquer outro ponto que não pertença ao cluster.

## Cluster baseado em densidade
Segundo essa definição, um cluster é uma região densa de pontos, separada por outras regiões de alta densidade e também por regiões de baixa densidade.

## Cluster baseado em similaridade
Segundo essa definição, um cluster é um conjunto de pontos que são similares, enquanto pontos em clusters diferentes não são similares.