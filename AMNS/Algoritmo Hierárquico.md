# Introdução
Os algoritmos hierárquicos funcionam com base em uma abordagem de agrupamento de dados utilizado em aprendizado de máquina. Seu funcionamento está baseado na construção de uma estrutura aninhada de clusters (classes).

# Tipos de algoritmos hierárquicos

## [[Algoritmo Hierárquico Aglomerativo]]
O algoritmo hierárquico aglomerativo começa com cada ponto sendo um cluster. A partir daí, o algoritmo vai fundindo clusters conforme o nível de proximidade entre eles.

## Algoritmo Hierárquico Divisivo
Ao contrário do algoritmo aglomerativo, o algoritmo divisivo funciona no sentido inverso: ele começa com um só cluster contendo todos os objetos do conjunto de dados e vai dividindo-os.
- - - 
# Vantagens e Desvantagens
## Vantagens
- Flexibilidade
	- Flexibilidade com relação ao nível de glanularidade da clusterização. Ao contrário do [[K-Means]], eles não requerem a especificação do número de clusters antecipadamente.
- Fácil utilização
- Determinístico
	- Ao contrário do K-means, aqui a clusterização é determinística, ou seja, sempre produz o mesmo resultado dado um mesmo conjunto de dados
- Dendrograma interpretável
- Oferecimento da visão de estrutura hierárquica
- No caso do [[Algoritmo Hierárquico Aglomerativo#Ligação mínima (single linkage)|single linkage]], pode detectar clusters de formas não esféricas
## Desvantagens
- Critério de terminação vago
- No geral, é sensível a ruídos e outliers (especialmente no caso do single-linkage)
- A única estrutura possível de ser formada é a de árvore
- Pode ser difícil de ser aplicado com conjunto de dados muito grandes
	- Principalmente por não poder ser facilmente visualizado com dendrograma
- É sensível a escolha da métrica de distância e critério de ligação
- Objetos agrupados em uma iteração não são reavaliados
