# Introdução
A análise de replicação é uma estratégia utilizada no contexto da [[Validação de Agrupamento]], que obtém um nível se satisfação a partir da comparação entre duas amostras de um mesmo conjunto de dados.

# Funcionamento
Suponha que temos um conjunto de dados $\pi$, que dividimos em duas parcelas $\pi_1$ e $\pi_2$.
A parcela $\pi_1$ passará por um algoritmo de agrupamento e determinará os centróides de cada cluster. 
Já a parcela $\pi_2$ será utilizada em dois casos. No primeiro caso, ela fará o mesmo procedimento feito em $\pi_1$, mas com seu próprio conjunto de dados. Paralelamente, a partição $\pi_2$ utilizará dos centróides descobertos por $\pi_1$ para clusterizar sua parcela de dados. Ao comparar ambos os cenários em $\pi_2$, diremos que as partições são estáveis se o resultado em ambos os cenários for idêntico ou muito parecido, isto é, em ambos os casos, cada ponto $x_i$ foi vinculado ao mesmo cluster.
![[src/image-5.png|Esquema gráfico da análise de replicação]]