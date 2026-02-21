# Introdução
A agregação é um tipo de [[Redução de Dimensionalidade]] que consiste na substituição de atributos originais por novos atributos, sendo esses novos atributos formados a partir da combinação de grupos dos atributos originais.
As principais técnicas de agregação são o [[Principal Component Analysis]] e [[Auto-encoders]].
![[image-18.png|Gráficos projetados com PCA e AE]]
# Limitação
A principal limitação das técnicas de agregação é que elas fazem com que o conjunto de dados perca o seu sentido original. Dessa forma, em usos como a inteligência artificial explicável, onde a preservação é necessária para poder interpretar os dados, a agregação pode não ser uma boa escolha.