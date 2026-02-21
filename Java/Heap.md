# Introdução
A memória heap é uma porção da memória de um programa. A heap armazena todos os objetos não primitivos do programa.
```java
public class Pessoa {
	int idade;
}

public void calcular() {
    int valorLocal = 10; // Stack
    // Ponteiro p -> Stack
    // Objeto p -> Heap
    // p.idade -> Heap
    Pessoa p = new Pessoa();
}
```