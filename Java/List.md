# Introdução
Em Java, `List` é uma [[Interface]] que refere-se a uma coleção ordenada de elementos.

# Implementações
Existem várias implementações de `List` em Java, mas a mais comum de todas é a `ArrayList`.
A  `ArrayList` é uma implementação de listas que utiliza um vetor (array) comum que aumenta de tamanho automaticamente quando fica cheio. Dessa forma, não é necessário definir de antemão a quantidade de objetos que estará presente na lista.
```java
List<String> listString = new ArrayList<>(); // <- Criação
listString.add("ElementoLista"); // <- Adição de elemento
listString.get(0) // <- Pega o primeiro elemento da lista
// o get retorna null caso o elemento não exista
```