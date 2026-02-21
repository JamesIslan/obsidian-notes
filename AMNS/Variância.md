# Introdução
A variância é uma medida de dispersão que mede o quão espalhados os dados de um conjunto estão da sua média. Em outras palavras, a variância mede a média dos desvios individuais ao quadrado
Intuitivamente, uma variância menor significa menor distância até a média, o que pode indicar um conjunto mais homogeneamente distribuído. Em contrapartida, uma variância maior significa maior distância até a média, o que pode indicar um conjunto heterogeneamente distribuído.
> [!tip]
> A variância está diretamente ligada com o formato de distribuição dos dados, de forma que um conjunto com menor variância se assemelha muito mais com uma [[Distribuição Normal]].

# Fórmula da Variância
$$
\large v = \frac{1}{n-1} \sum^n_{i=1}(x_i - \overline{x})^2
$$
onde $\overline{x}$ é a média do conjunto de valores.
> [!info]
> A fórmula da variância é uma instanciação da fórmula do [[Momento]], quando $k = 2$
# Limitação
A variância é uma medida sensível a outliers, pois ela vai elevar ao quadrado os desvios entre a média e os outliers, que será muito maior. Por este motivo, é necessário tomar cuidado ao utilizar.