# Introdução
Em estatística, a informação $I(x)$ mede o nível de "surpresa" de um evento. Basicamente, se um evento tem alta probabilidade de acontecer, eles carregam pouca informação, e portanto a surpresa é baixa. Do contrário, se um evento tem baixa probabilidade de acontecer, eles carregam muita informação, e portanto a surpresa é baixa.
#### Exemplos
- Evento: Amanhecer amanhã
	- Probabilidade 1.0 -> Nenhuma informação (baixa surpresa)
- Evento: Girar uma moeda e cair cara
	- Probabilidade 0.5 -> Informação moderada (surpresa moderada)
- Evento: Rolar um dado e cair o número 6
	- Probabilidade: 1/6 -> Informação maior (alta surpresa)
- Evento: Ganhar na loteria
	- Probabilidade: 1/10⁷ -> Informação enorme (Altíssima surpresa)

> [!note]
> A informação é inversamente proporcional à probabilidade de ocorrência do evento

- - - 
# Quantificação de informação (surpresa)
Para quantificar a surpresa, é necessária uma função $I(x)$ que respeite três propriedades:
- Se a probabilidade $p(x)$ é pequena, $I(x)$ deve ser grande
- Se a probabilidade $p(x)=1$, $I(x)$ deve ser $0$
- Para eventos independentes, a informação deve ser aditiva
$$
\large I(x) = -log\ p(x)
$$
onde $I(x)$ é a informação carregada pelo evento $x$
> [!tip]
> A utilização da escala logaritmica serve apenas pra que possamos somar as informações de eventos independentes
> $$\large log(P(A)⋅P(B))=logP(A)+logP(B)$$