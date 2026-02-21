# Introdução
O índice Dunn é uma métrica de [[Validação de Agrupamento#Critérios Relativos|critérios relativos]]. Ele se baseia na razão entre a separação mínima entre os clusters e o diâmetro máximo de um cluster. Quanto maior o índice, melhor é a qualidade do agrupamento.
# Fórmula
$$
\large D = \frac{\min_{a \neq b} d(C_a, C_b)}{\max_{k} \text{diam}(C_k)}
$$
$$
\large d(C_a, C_b) = \min_{\mathbf{x_i} \in C_a, \mathbf{x_j} \in C_b} d(\mathbf{x_i}, \mathbf{x_j})
$$
$$
\large \text{diam}(C_l) = \max_{\mathbf{x_i}, \mathbf{x_j} \in C_l} d(\mathbf{x_i}, \mathbf{x_j})
$$
> [!tip]
> Podemos imaginar esse índice como um "desafio". Ele pega o pior cenário para ambos os casos: A menor distância entre os clusters (que é uma coisa ruim para a separação), dividido pela maior distância interna (que também é ruim para a separação). Se o conjunto de dados mesmo assim conseguir "se superar" e gerar um valor alto para o índice Dunn, isso significa que o conjunto está bem separado.

# Vantagens e desvantagens
- Vantagens
	- Considera tanto a separação dos clusters (atributo externo) quanto a coesão do cluster (atributo interno)
	- Favorece conjuntos de dados onde os clusters são compactos e estão bem separados
- Desvantagens
	- É extremamente sensível a outliers
		- Um único ponto um pouco mais deslocado do restante em um cluster faz o diâmetro do cluster aumentar e o índice despencar
	- Possui alto custo computacional
		- Pois precisa calcular distâncias entre todos os pares de clusters
