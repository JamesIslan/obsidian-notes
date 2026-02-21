# Introdução
A memória stack é uma porção da memória principal de um computador (memória RAM), alocada para um programa que está em execução. A memória stack armazena o empilhamento das chamadas de métodos do programa.

# Exemplo
O código abaixo é um exemplo de fatorial recursivo com Java. A memória stack armazena tanto a chamada do método `fatorial()` com `n=10` (primeira chamada), quanto todas as outras chamadas recursivas da função. Quando a função principal acaba a sua execução, os valores primitivos (nesse caso, `n`), são todos apagados da stack, liberando, assim, espaço para outras funções. 
```java
public static int fatorial(int n){
	if(n == 1){
		return 1;
	}
	return n * fatorial(n-1);
}

int valor = fatorial(10);
```
> [!note]
> Objetos que não são primitivos são armazenados na [[Heap]]