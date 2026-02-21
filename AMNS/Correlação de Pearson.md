# Introdução
A correlação de Pearson é uma métrica para verificar a similaridade entre dois objetos.

# Fórmula
$$
\large \rho = \frac{cov(X, Y)}{\sqrt{var(X) \cdot var(Y)}}
$$

# Interpretação Geométrica
- Correlação = 1
	- Os vetores dos objetos são paralelos e apontam no mesmo sentido (ângulo 0º)
- Correlação = -1
	- Os vetores dos objetos são paralelos e apontam em sentidos opostos (ângulo 180º)
- Correlação = 0
	- Os vetores dos objetos são ortogonais (ângulo 90º)
# Conversão para medida de distância
$$
\large d(x_i, x_j) = 1 - |\rho(x_i, x_j)|
$$

# Características
A correlação de Pearson é insensível a diferenças na magnitude dos atributos. No entanto, é sensível a outliers.
É um bom método para ser utilizado em casos onde apenas o padrão de variação dos valores dos atributos dos objetos é importante.