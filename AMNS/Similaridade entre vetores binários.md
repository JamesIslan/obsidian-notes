# Introdução
A similaridade entre vetores binários é uma estratégia para cálculo de similaridade que pode ser usada com conjuntos de objetos cujos atributos possuem valores binários.
> [!note]
> Um exemplo disso é uma base de dados que possui apenas atributos booleanos.

# Exemplificação
Considere que, em uma base de dados qualquer, dois objetos $x$ e $y$ binários. Sendo assim, a similaridade pode ser calculada da seguinte forma:
- M00: Nº de atributos onde $x = 0$ e $y = 0$
- M11: Nº de atributos onde $x = 1$ e $y = 1$
- M01: Nº de atributos onde $x=0$ e $y = 1$
- M10: Nº de atributos onde $x=1$ e $y=0$

A partir dessa definição, é possível utilizar o [[Coeficiente de Casamento Simples]] e o [[Coeficiente Jaccard]] 