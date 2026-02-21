# Introdução
A validação de agrupamento é a etapa da análise de agrupamento onde se avalia e compara diferentes algoritmos na base de dados em questão. Essa etapa é de extrema importância pois ajuda a visualizar se o resultado obtido é bom o suficiente, isto é, se sua estrutura é válida. 
Como não há a presença de rótulos que indiquem o sucesso da validação, a solução é partir para índices estatísticos.
> [!warning]
> É importante ressaltar que, em se tratando de uma tarefa supervisionada, não existe um resultado correto esperado, pois, se houvesse um conjunto que pudesse ser comparado com os resultados obtidos, a tarefa deixaria de ser não supervisionada e passaria a ser supervisionada.

- - - 
# Critérios de Validação
A validação estatística se baseia em critérios de validação, que expressam a estratégia utilizada para validar a estrutura. Existem três principais tipos de critérios de validação:
- Critérios relativos
	- Os critérios relativos são aqueles que comparam agrupamentos com relação a algum aspecto específico
		- Por exemplo, estabilidade do agrupamento
	- Podem ser usados para comparar diversos algoritmos de agrupamento, bem como para determinar os parâmetros desses algoritmos
		- Por exemplo, definir o número de clusters
- Critérios internos
	- Os critérios internos medem a qualidade do agrupamento com base apenas nos próprios dados
- Critérios externos
	- Os critérios externos avaliam a qualidade do agrupamento de acordo com uma estrutura estabelecida previamente
## Critérios Relativos
A forma mais comum de uso para os critérios relativos é a de calcular valores para vários agrupamentos que estão sendo comparados. Nesse contexto, o melhor agrupamento será aquele que se destacar segundo alguma métrica, como máximo e mínimo.
- [[Variância Intracluster]]
- [[Conectividade]]
- [[Índice Dunn]]
- [[Índice Davies-Bouldin]]
- [[Índice Calinski-Harabasz]]
- [[Silhueta]]
## Critérios externos e internos
Os critérios externos e internos se baseiam em testes estatísticos. Eles medem o quanto um resultado confirma ou não uma hipótese.
Geralmente esses testes tem um maior custo computacional

### Critérios internos
Os critérios internos medem o grau com que uma partição obtida representa uma estrutura presente nos dados. Dessa forma, eles levam em consideração a disposição inicial do conjunto de dados e a partição gerada após a execução do algoritmo.

![[image-41.png|Esquema da validação por critérios internos]]

### Critérios externos
Os critérios externos medem o quanto o agrupamento obtido após a execução do algoritmo confirmam uma hipótese pré-especificada.
![[image-42.png|Esquema da validação por critérios externos]]
#### Índice Rand
O índice rand é um exemplo de índice externo. Ele mede a probabilidade de dois objetos pertencerem ao mesmo cluster ou a clusters diferentes dados dois conjuntos de dado distintos.
$$
\large R(\pi^e, \pi^r) = \frac{(a_1 + a_4)}{M}
$$
- $a_1$ é o número de pares de objetos que estão no mesmo cluster em ambos os conjuntos
- $a_4$ é o número de pares de objetos que estão em clusters diferentes em ambos os conjuntos
- $M$ é o universo total de combinações de pares possíveis
	- $\large M = \frac{n(n-1)}{2}$
#### [[Coeficiente de Jaccard|Índice Jaccard]]