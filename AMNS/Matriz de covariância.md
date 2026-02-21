# Introdução
A matriz de covariância contém a covariância entre atributos. A covariância entre dois atributos mede a relação linear entre duas variáveis, isto é, o grau com que esses dois atributos variam juntos.
# Esquema da matriz de covariância
![[image-12.png]]

> [!note]
> As diagonais principais da matriz de covariância sempre são iguais a 1, pois trata-se da comparação de um determinado atributo com ele mesmo. 

![[image-13.png|378x188]]

# Interpretação da covariância
- $cov(x_i, x_j) \approx 0$
	- Atributos não têm relação linear
- $cov(x_i, x_j) > 0$
	- Quando um atributo aumenta, o outro aumenta (diretamente proporcionais)
- $cov(x_i, x_j)  < 0$
	- Quando um atributo aumenta o outro diminui (inversamente proporcionais)