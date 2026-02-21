# Introdução
Os autovetores são vetores especiais cujas direções não mudam após a aplicação de uma transformação linear. A transformação pode esticar ou encolher o vetor, mas não vai fazê-lo rotacionar.
No contexto de matrizes, os autovetores representam direções invariantes de uma matriz.
Cada autovetor tem associado a ele um [[Autovalores|autovalor]], que indica o quanto ele é escalado.

> [!info]
> Para todo autovetror, é verdadeira a seguinte equação
> $$Av = \lambda v$$
> "Se multiplicar o vetor $v$ pela matriz $A$ é o mesmo que multiplicar $v$ pelo escalar $\gamma$, então $v$ é um autovetor".

# Cálculo de autovetores
1. Igualamos o produto pela matriz ao produto pelo escalar
	- $Av = \lambda v$
2. Passamos o $\lambda v$ para a esquerda
	- $(A - \lambda I)v = 0$
	- OBS: Precisamos colocar a matriz identidade junto ao $\lambda$ para que a subtração seja possível
3. Para que a equação acima tenha uma solução interessante (onde o vetor v **não** é zero), a matriz precisa ser "singular" (não ter inversa). Para isso, precisamos igualar o determinante a 0.
	- $det(A - \lambda I) = 0$
	- OBS: Ao calcular esse determinante e igualar a 0, você cai em uma equação polinomial. As raízes dessa equação são os autovalores.
4. Para cada autovalor $\lambda_i$ encontrado na equação acima, é possível substituí-la na equação abaixo para encontrar o vetor $v_i$ correspondente.
	- $(A - \lambda_i I)v_i = 0$

# Autovetores da matriz de covariância
Os autovetores da [[Matriz de covariância|matriz de covariância]] indicam as direções principais de variação dos dados. Eles são mutuamente ortogonais, pelo fato da matriz ser simétrica. Cada autovalor associado a cada vetor expressa a variância na direção em questão.
> [!note]
> Ordenando os autovetores em ordem crescente de variância, obtemos os $k$ componentes principais utilizados no [[Principal Component Analysis|PCA]].

![[src/image-15.png|Autovetores da matriz de covariância|330x253]]