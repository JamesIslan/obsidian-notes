# Introdução
O `@Autowired` é uma anotação Spring que faz a injeção automática de um Service dentro de um Controller.
```java
@RestController
@RequestMapping("/hello-world")
public class HelloWorldController {

@Autowired
private HelloWorldService helloWorldService;

// ...

}
```