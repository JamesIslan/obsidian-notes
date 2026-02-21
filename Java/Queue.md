# Introdução
Em Java, `Queue` é uma [[Interface]] que refere-se a uma coleção de elementos encadeados (linkados). São como uma fila de elementos.
# Implementações
A implementação mais comum da `Queue` em Java é a `LinkedList`.
```java
Queue<String> queue = new LinkedList<>();
queue.add("ElementoQueue1"); // Modo inseguro de adicionar
queue.offer("ElementoQueue2"); // Modo seguro de adicionar
queue.peek(); // Espia quem é o primeiro elemento
queue.poll(); // Pega o primeiro elemento e remove ele do conjunto
```