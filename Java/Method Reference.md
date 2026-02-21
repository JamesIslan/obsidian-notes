# Introdução
Em Java, method reference é uma técnica que permite que simplifica o funcionamento de uma chamada de método.
O method reference é normalmente emplacado como uma alternativa às `lambdas`.

# Funcionamento
Vamos ver o funcionamento do method reference através de uma comparação com as `lambdas` convencionais. Veja os dois exemplos a seguir de iteração em uma lista
```java
// Utilizando lambda
lista.forEach(s -> System.out.println(s));
```

```java
// Utilizando method reference
lista.forEach(System.out::println());
```