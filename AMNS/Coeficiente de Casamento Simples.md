# Introdução
O coeficiente de casamento simples (CCS) é um método para calcular similaridade entre vetores binários. Ele funciona com base na razão entre o número de atributos coincidentes e o número total de atributos.

# Fórmula
$$
\large CCS = \frac{M_{11} + M_{00}}{M_{01} + M_{10} + M_{11} + M_{00}}
$$
# Exemplo
![[image-29.png|470x84]]

- $M_{00} = 2$
- $M_{01} = 3$
- $M_{10} = 4$
- $M_{11} = 3$
Dessa forma, $CCS = \frac{5}{12} \approx 0.42$