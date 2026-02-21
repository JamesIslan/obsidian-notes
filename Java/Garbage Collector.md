# Introdução
Em Java, o garbage collector é um método para cuidar da memória do programa em execução, garantindo que espaços de memória com informações inutilizadas sejam removidos e o espaço seja liberado.
Por exemplo, imagine que em um programa Java há a instanciação de um objeto. Enquando o objeto em si fica na memória [[Heap]], a referência de memória fica na [[Stack]]. Em um cenário onde não há garbage colector, caso a referência seja removida da stack, o objeto ainda continuará ocupando espaço na heap, o que pode se tornar um problema caso aconteça mais vezes.

# Tipos de garbage collector em Java

## Serial GC
O Serial GC é o garbage collector mais simples do Java. Ele utiliza apenas 1 thread do processador para realizar a coleta de lixo. **O Serial GC pausa a aplicação** completamente durante a limpeza (daí vem o nome serial / não paralelo). 
### Casos de uso não recomendado
Devido a essa pausa, o Serial GC pode ser um problema em casos onde há uma exigência por respostas rápidas.
Um exemplo claro onde o Serial GC não seria interessante de ser utilizado é um programa que possui uma interface gráfica complexa, onde o usuário interage constantemente. Os travamentos causados pelo Serial GC podem fazer com que a experiência de uso do programa seja prejudicada.
### Casos de uso recomendado
Um caso de uso recomendado para o Serial GC é um programa CLI (linha de comando), onde os "travamentos" não são facilmente perceptíveis pelos usuários. 
Outro caso de uso para o Serial GC são sistemas onde há pouca memória disponível, como é o caso de sistemas embarcados.

## Parallel GC
O Parallel GC contrapõe o Serial GC, pois ele fornece um poder de processamento maior. Diferentemente do Serial GC, o Parallel GC vai utilizar diversas threads do processados para realizar a coleta de lixo. Ou seja, o Parallel GC faz com que o programa continue rodando mesmo quando a coleta de lixo está sendo realizada.
### Casos de uso recomendado
O Parallel GC é recomendado para casos onde há a disponibilidade de múltiplos processadores, pois consegue diminuir a carga de trabalho entre as threads que estão sendo utilizadas.
### Casos de uso não recomendado
O Parallel GC não é muito recomendado para casos onde a previsibilidade é um fator crucial. Também não é recomendado para sistemas que exigem baixa latência.

## G1 GC
O G1 (Garbage First) é um coletor de lixo que equilibra as características do Serial GC e do Parallel GC. Sendo assim, o G1 GC equilibra o throughput (dados processados em um determinado espaço de tempo) do Parallel GC e a baixa latência do Serial GC.
Para isso, o G1 GC realiza uma separação da região de memória do nosso programa em regiões menores. Feito isso, o coletor foca primeiro naquelas microrregiões de memória que estão lotadas. 
O fato de o G1 GC priorizar as regiões de memória mais lotadas faz com que ele não precise vasculhar toda a memória Heap de uma vez, o que melhora significativamente o seu desempenho.
Outra característica interessante do G1 GC é que a pausa de tempo realizada para a coleta de lixo é configurável.
> [!note]
> Desde o Java 9, esse é o Garbage Collector padrão do Java.

### Casos de uso recomendado
Servidores web, servidores de bancos de dados.
### Casos de uso não recomendado
O G1 GC também não é uma opção interessante para programas pequenos ou que rodem em um hardware muito limitado, como sistemas embarcados. O motivo de ele não ir bem em hardwares com CPU fraca é que o G1 GC utiliza um algoritmo pra tentar prever quais regiões de memória vão estar lotadas, o que requer uma CPU um pouco mais forte.

## Z GC
O Z GC é um garbage collector focado exclusivamente na redução máxima de latência. 
### Casos de uso recomendado
O Z GC é recomendado para programas que não podem ser pausados em hipótese alguma, ou seja, aplicações extremamente críticas. Um exemplo disso é uma aplicação de monitoramento de saúde ou de bancos. Outro caso de uso recomendado é para aplicações que fazem uso de uma memória Heap muito grande
### Casos de uso não recomendado
O Z GC não é recomendado para sistemas que tenham alta disponibilidade de processamento, pois ele exige bem mais que os outros coletores. Também não é recomendado para sistemas com altos workloads.

## Shenondoah
O Shenondoah é um garbage collector criado pela Red Hat para a sua distribuição do Java. Ele é semelhante ao Z GC, mas utiliza algoritmos diferentes para chegar no mesmo resultado.
### Casos de uso recomendado
Os casos de uso para o Shenondoah são semelhantes ao do Z GC, mas o Shenondoah também é bom para trabalhar com sistemas distribuídos. 