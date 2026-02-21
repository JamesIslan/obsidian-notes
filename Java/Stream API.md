# Introdução
Em Java, Stream API é um recurso que permite a realização de operações funcionais (`filter()`, `map()`, `reduce()`) em coleções (como [[Set]]).

# Exemplo
```java
List<String> list = new ArrayList<>();
list.add("Islan Santos"); // <- sai
list.add("Joamerson Islan"); // <- fica
list.add("Joamerson Santos"); // <- fica
list.add("Joamerson Amaral"); // <- fica
list.add("Islan Amaral"); // <- sai

// Aplicação do Stream API
List<String> listaFiltrada = list.stream().filter(
	nome -> nome.startsWith("Joamerson")
).toList();

System.out.println("Lista de Joamersons: " + listaFiltrada);
```

> [!warning]
> Quando usamos o `.stream()` na nossa lista, estamos transformando ela em uma stream, que não é uma coleção. Por esse motivo, precisamos retransformar de novo usando o `.toList()` após realizar as operações.

