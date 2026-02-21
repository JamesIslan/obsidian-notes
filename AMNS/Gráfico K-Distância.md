# Introdução
O gráfico K-distância é um método utilizado no [[DBSCAN]] para encontrar o valor ideal para o raio $\epsilon$ de scan. 

# Funcionamento
1. Dado um conjunto de dados $D$, para cada ponto $p \in D$, calcule a distância entre $p$ e o k-ésimo vizinho mais próximo, onde $k = MinPts$. 
2. Ordene as distâncias em ordem crescente (ranking)
3. Plote a curva resultante de distância por pontos
	- O valor de transição (cotovelo) do gráfico indica o valor ideal para $\epsilon$
![[image-40.png|Gráfico K-Distância|319x265]]