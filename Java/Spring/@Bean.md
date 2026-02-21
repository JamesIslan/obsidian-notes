# Introdução
O `@Bean` é uma anotação do Spring que diz para uma classe [[@Configuration]]. O `@Bean` é utilizado dentro do `@Configuration`, dizendo ao Spring que um determinado objeto deve ser colocado no Application Context do framework. Dessa forma, o Spring vai saber utilizar o [[@Autowired]] com objetos desse tipo.

# Exemplo
```java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```