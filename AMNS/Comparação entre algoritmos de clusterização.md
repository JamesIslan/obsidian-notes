# [[K-Means]]
- Complexidade computacional: $O(n * k * t)$
	- Complexidade baixa
	- n = pontos; k = clusters, t = iterações
- É bom para ser usado em datasets grandes e bem separados em clusters esféricos
# [[Algoritmo Hierárquico]]
- Complexidade computacional: $O(n^2)$
	- Complexidade alta
- É bom para ser usado em datasets de pequeno e, no máximo, médio porte, quando se deseja ter uma visão detalhada sobre os agrupamentos
	- O dendrograma gerado facilita muito a interpretabilidade
# [[DBSCAN]]
- Complexidade computacional: O$(n \ log \ n)$
- É bom para usar com conjuntos de dados onde clusters possuem formas arbitrárias e há presença de ruídos ou outliers