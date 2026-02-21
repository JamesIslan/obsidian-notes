# Introdução
O `@Configuration` é uma anotação do Spring que serve para determinar uma classe Java como sendo uma classe de configuração. Isso serve principalmente para que o Spring saiba fazer a injeção de componentes provenientes de bibliotecas de terceiros através do [[@Autowired]].

# Exemplo
No exemplo abaixo, estamos criando uma classe de configuração que utiliza um [[@Bean]] para adicionar o objeto do tipo `RestTemplate` ao Application Context do Spring.
```java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}

// Agora o Spring saberá gerenciar com @Autowired v
@Autowired
private RestTemplate restTemplate;
```