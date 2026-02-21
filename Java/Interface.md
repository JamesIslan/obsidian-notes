# Introdução
Interfaces em Java são como "blueprints" que guiam a criação de uma classe. As interfaces estipulam um funcionamento esperado de uma classe.
Formalmente falando, interfaces são [[Classes Abstratas]] que não podem ser instanciadas.

# Exemplo
Imagine que estamos criando um sistema de pagamentos. Podemos criar uma interface `MetodoPagamento` que define o que deve ser feito, mas não como deve ser feito.
```java
public interface MetodoPagamento {
	void pagar(double valor);
}
```
Mais tarde, podemos fazer a implementação do método de pagamento Pix:
```java
public class Pix implements MetodoPagamento {
    @Override
    public void pagar(double valor) {
        System.out.println("Processando PIX de R$ " + valor + " (Instantâneo)");
    }
}
```