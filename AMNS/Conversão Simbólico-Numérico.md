# Introdução
A Conversão Simbólico-Numérico ocorre quando se deseja transformar um atributo do tipo simbólico (categórico) em um número

# Abordagens
## Atributo Simbólico binário
Quando o atributo simbólico é binário, ou seja, só assume dois valores, ele pode ser representado com apenas um dígito binário (0 ou 1).
- Atributo nominal (sem ordem)
	- O dígito binário representa presença / ausência
		- 0 Ausência / 1 Presença
		- Exemplo: Presença de manchas na pele de uma pessoa
- Atributo ordinal (com ordem)
	- O dígito binário representa o menor e maior valor
		- 0 Menor / 1 Maior
		- Exemplo: Cabelo curto ou longo
## Atributo Simbólico n-ário
A conversão quando o valor simbólico de entrada possui mais de dois valores possíveis vai seguir caminhos distintos, a depender se o atributo simbólico é nominal ou ordinal.
### Atributo nominal n-ário
Sabendo que o atributo nominal não deve possuir qualquer noção de ordem, por natureza; deve-se preservar esse comportamento. Isso significa que a diferença entre quaisquer valores numéricos pós conversão deve ser a mesma.
A solução para este problema vem da codificação *1-of-c*, também chamada de *one-hot encoding*. Nessa codificação, cada posição da sequência binária corresponde a um valor possível do atributo nominal. Em outras palavras, é realizada uma separação do atributo nominal em *n* novos atributos, onde *n* é o número de valores possíveis do atributo original.
![[image-15.png|Exemplo de aplicação de one-hot encoding]]

> [!note]
> Essa codificação é boa pois segue a [[Distância de Hamming]], de modo que a distância entre quaisquer dois valores é sempre 2. Se a distância é sempre a mesma, preserva-se a não existência de ordenação.

Outra forma de representar atributos simbólicos com mais de um valor é através de [[Pseudoatributos]]. 

### Atributo ordinal n-ário
Ao contrário do atributo nominal, o atributo ordinal possui em seu significado uma noção de ordem entre seus valores. Sendo assim, ao realizar uma conversão, essa noção precisa ser mantida.
A solução para este caso é ordenar os valores e codificar cada posição da ordem utilizando um número inteiro ou real.
![[image-17.png]]