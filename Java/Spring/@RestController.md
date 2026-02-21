# Introdução
O `@RestController` é uma anotação existente dentro do Spring Boot. Essa anotação abstrai outras duas anotações: `@Controller` e `@ResponseBody`.

# @Controller
Essa é uma anotação que marca a classe como um componente Spring capaz de receber requisições HTTP e manuseá-las corretamente.

# @ResponseBody
Essa é uma anotação que diz ao Spring que o objeto retornado pelos métodos dessa classe não é uma tela ou página da web, mas apenas os dados. Dessa forma, o Spring sabe que o resultado pode ser convertido para um formato como JSON e colocado no corpo (body) da resposta HTTP.