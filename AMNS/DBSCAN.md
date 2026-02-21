# Introdução
O DBSCAN é um algoritmo de clusterização baseado em densdade. Ele surgiu da necessidade de um algoritmo que pudesse identificar clusters de formas arbitrárias e que não fosse necessário explicitar a quantidade de clusters de antemão.

# Funcionamento
O DBSCAN funciona com base na ideia de que um cluster é uma região de alta densidade de pontos, separada por regiões de baixa densidade. Sendo assim, os clusters se comportam como picos em uma função densidade.
O DBSCAN utiliza dois parâmetros principais: raio $\epsilon$ e quantidade mínima de pontos. Para cada ponto $p$, ele verifica quantos outros pontos vizinhos existem dentro de uma bola de raio $\epsilon$ e centro $p$. Se a quantidade de pontos vizinhos estiver dentro da quantidade mínima de pontos, a região é uma candidata a cluster; se não tiver a quantidade mínima, a região é considerada ruído.
O algoritmo expande os clusters de forma progressiva, explorando a vizinhança dos pontos densos (aqueles que são candidatos a cluster). O resultado do DBSCAN são clusters de formas arbitrárias e pontos ruidosos.
![[image-37.png|Região de cluster e ruído no DBSCAN]]
- - -
# Tipos de pontos
O DBSCAN trabalha com 3 principais tipos de pontos:
- Núcleo
	- São pontos cuja vizinhança contém pelo menos a quantidade mínima de pontos especificada.
- Fronteira
	- São pontos que não são núcleo pois não possuem a quantidade mínima de pontos especificada, mas estão na vizinhança de um ponto que é núcleo.
- Ruído
	- São pontos que não são núcleo nem fronteira, ou seja, não possuem vizinhança significativa nem estão na vizinhança de um ponto núcleo.
- - - 
# Conexão entre pontos
## Alcançabilidade por densidade
Em um determinado conjunto de dados, um ponto $p$ é alcançável por densidade a partir de $q$ se existe uma cadeia de pontos $p = q, ..., p_n = p$ tal que, para cada ponto $p_{i+1}$:
- $p_{i+1} \in N_{\epsilon}(p_i)$
	- Ou seja, o ponto $p_{i+1}$ está na vizinhança do ponto anterior a ele
- $|N_{\epsilon}(p_i)| \geq MinPts$
	- Condição de ponto núcleo
> [!note]
Em outras palavras, a alcançabilidade por densidade diz que é possível caminhar do ponto de origem $q$ até o ponto de destino $p$ passando por pontos núcleo.

![[image-39.png|Exemplo de alcançabilidade por densidade]]
### Características
A alcançabilidade por densidade é simétrica para pares onde as extremidades são compostas por pontos núcleo. No entanto, se uma das bordas não for ponto núcleo, a relação será assimétrica, pois o ponto de borda não poderá formar uma zona de pontos para iniciar o encadeamento.

## Conectividade por densidade
A conectividade por densidade se aplica em casos onde dois pontos de fronteira pertencentes ao mesmo cluster não são alcançáveis por densidade entre si. Nesse caso, utilizaremos um ponto $o$ como "âncora".
Ou seja, dois pontos $p$ e $q$ são conectados por densidade se existir um ponto $o$ tal que 
- $p$ é alcançável por densidade a partir de $o$
- $q$ é alcançável por densidade a partir de $o$
> [!tip]
Se dois pontos são alcançáveis por densidade, então eles automaticamente são conectados por densidade, já que há garantia de existir um ponto $o$ que faça a ponte entre ambos.

- - - 
# Algoritmo
1. Escolha um ponto do conjunto de dados que ainda não foi visitado
2. Encontre sua vizinhança de raio $\epsilon$
	1. Se $|N_{\epsilon}(p)| < MinPts$, marque $p$ como ruído (pode mudar depois)
	2. Se $|N_{\epsilon}(p)| \geq MinPts$, marque $p$ como ponto núcleo, iniciando um novo cluster
3. Expanda o cluster
	1. Adicione ao cluster todos os pontos que pertencem a vizinhança de $p$
	2. Para cada vizinho de $p$, repita o passo 2, adicionando também sua vizinhança
	3. Repita o processo até não haver mais pontos alcançáveis por densidade
4. Continue até visitar todos os pontos do conjunto de dados
- - - 
# Escolha de parâmetros
## O parâmetro $\epsilon$
O parâmetro $\epsilon$ define o raio da bola de centro $p$ que será usada para realizar a varredura por pontos vizinhos. É importante salientar que a escolha do valor para $\epsilon$ impacta diretamente no resultado no algoritmo:
- Valores de $\epsilon$ baixos demais
	- Se os valores são muito baixos, então a bola utilizada na varredura é muito pequena. Isso pode fazer com que o algoritmo descarte muitos pontos que deveriam fazer parte da vizinhança, classificando-os erroneamente como "ruído"
- Valores de $\epsilon$ altos demais
	- Se os valores são muito altos, isso significa que a bola será maior, portanto capaz de detectar mais pontos de vizinhança. Isso pode fazer com que pontos que estão na realidade em clusters distintos se fundam em um único cluster
> [!tip]
Uma fórmula usada para decidir o $\epsilon$ é o [[Gráfico K-Distância]]
## O parâmetro $MinPts$
O parâmetro $MinPts$ define a quantidade mínima de pontos que deve estar contido na bola de centro $p$ para que ela vire uma candidata a cluster. Assim como o valor de $\epsilon$, alterar $MinPts$ pode causas comportamentos bem diferentes:
- Valores de $MinPts$ muito baixos
	- Se a quantidade mínima de pontos para formar um cluster é baixa, então isso vai resultar em clusters pequenos e frágeis.
- Valores  de $MinPts$ muito altos
	- Se a quantidade mínima de pontos para formar um cluster é muito alta, então apenas regiões muito densas de pontos podem virar clusters. Isso é prejudicial em casos onde diferentes clusters possuem diferentes densidades de pontos
> [!tip]
Uma fórmula usada para decidir o $MinPts$ é
$$MinPts \geq \text{n dimensoes}+1$$
