# Introdução
Em Java, uma `record` é uma classe imutável, isto é, uma classe cujos objetos instanciados não podem ser alterados após a criação.
Uma classe `record` gera automaticamente os métodos de `equals()`, `hashcode()`, `toString()` e `getters()`.

# Utilização
Os records em Java são amplamente utilizados em DTO's (Data Transfer Objects), que são objetos criados com o intuito de transferir dados de um local para outro.
Por exemplo, em um sistema web, o back-end recebe uma requisição HTTP com dados no `body`. Em seguida, esses dados são extraídos e enviados a um  objeto `record`, para depois ser repassado para um banco de dados, por exemplo. O `record` cai bem nesse caso pois não estamos precisando (nem querendo) que nossos dados sejam alterados no meio do processo.

# Exemplo
```java
public record Carro(String modelo, String cor, int ano, String placa){
}

Carro sandero = new Carro("Sandero", "Preto", 2020, "ABC-1234")
sandero.ano() // <-- getter para o atributo `ano`

sandero.ano = 2021; // <-- proibido devido a imutabilidade
```