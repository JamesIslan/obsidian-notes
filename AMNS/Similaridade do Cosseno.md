# Introdução
A similaridade do cosseno é uma métrica usada para medir o grau de similaridade entre dois pontos. Resumidamente, seu cálculo irá revelar se dois vetores estão na mesma direção ou não.
![[image-28.png|280x278]]

# Fórmula
$$
\large cos(\theta) = \frac{A \cdot B}{||A|| ||B||}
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
\large d(x_i, x_j) = 1 - |cos(x_i, x_j)|
$$
# Características
Uma característica muito importante é que a similaridade do cosseno é insensível a diferenças na magnitude dos atributos. Sendo assim, pode ser mais robusto com atributos em diferentes escalas.
![[image-27.png|422x196]]

