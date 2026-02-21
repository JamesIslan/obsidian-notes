# Introdução
O Principal Component Analysis (PCA) é uma técnica de redução de dimensionalidade altamente empregada em aprendizado de máquina não supervisionado.
O PCA se baseia no fato de que em muitos conjuntos de dados, existem variáveis correlacionadas. Isso cria redundância de informação e dificulta análises. Dessa forma, o PCA busca novas variáveis não correlacionadas (componentes principais). O objetivo é reduzir a dimensionalidade preservando o máximo de variância.
# [[Autovetores#Autovetores da matriz de covariância|Autovetores da matriz de covariância]]

# Projeção nas componentes
Depois do cálculo dos autovetores da matriz de covariância, cada ponto é projetado no novo eixo formado pelos autovetores. O resultado disso é uma representação compacta e não correlacionada. 
![[src/image-16.png|Projeção dos componentes principais]]