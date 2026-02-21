# Introdução
A discretização é um processo de transformar valores numéricos em intervalos (categorias). Neste método, cada intervalo de valores numéricos recebe um valor qualitativo (categoria).
- - - 
# Tipos de Discretização
## Discretização supervisionada
Nesse caso, utiliza-se informação da classe de forma explícita. Normalmente gera um resultado melhor, uma vez que existe menor brecha para mistura de classes.
## Discretização não supervisionada
Nesse caso, não se utiliza as informações de classe de forma explícita.
- - - 
# Métodos de Discretização
Existem diversos métodos para se realizar a discretização, mas os mais conhecidos são os métodos paramétricos e não paramétricos.
## Método Paramétrico
No método paramétrico, o usuário influencia na definição dos intervalos. Por exemplo, discretizar um atributo "duração de filme" de  forma paramétrica significa definir quais são os intervalos de duração necessários para um filme ser considerado "Curta metragem", "Média metragem" ou "Longa metragem".
## Método Não Paramétrico
Diferentemente do método paramétrico, aqui não se utiliza interferência do usuário. Ao invés disso, são utilizadas apenas as informações presentes nos valores dos atributos.
- - - 
# Estratégias de discretização
Algumas estratégias de discretização podem ser utilizadas a fim de se obter um melhor resultado em um determinado cenário. Algumas das estratégias são:
- Separação por intervalos iguais
	- Os intervalos numéricos de cada classe são iguais, com possível desbalanceamento na quantidade de registros pertencentes a cada uma.
- Separação por frequências iguais
	- Os intervalos numéricos são definidos de forma a igualar a quantidade de registros em cada uma, potencialmente gerando classes com intervalos distintos.
- Algoritmos de agrupamento
	- K-means, DBSCAN, etc.
- Inspeção visual