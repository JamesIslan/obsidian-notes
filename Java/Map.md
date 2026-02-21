# Introdução
Em Java, `Map` é uma interface que refere-se a uma coleção de elementos que possui chave e valor
# Implementações
A implementação mais comum de `Set` no Java é a `HashMap`.
```java
Map<Integer, String> setMap = new HashMap<>(); // <- Criação
setMap.put(10, "ElementoMap"); // <- Adição de elemento
setMap.get(10); // <- Pega o elemento na chave 10
// o get retorna null caso o elemento não exista
```