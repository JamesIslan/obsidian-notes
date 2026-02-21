# Introdução
Os generics em Java são como "etiquetas" que permitem que trechos de código funcione com diferentes tipos de dados (classes), mantendo a segurança da compilação.
> [!note]
> O foco principal do uso dos generics está em coleções, como [[List]], [[Set]], [[Map]] e [[Queue]].
# O problema
Os generics foram adicionados no Java 5. Antes da sua adição, quando criávamos uma coleção em Java, essa coleção aceitava qualquer tipo de objeto `Object`. Os problemas que isso causava eram principalmente dois:
1. Insegurança nos tipos
	- Se não sabemos qual tipo de dado estamos esperando receber como saída, dificilmente saberemos como lidar com esse dado.
2. Necessidade de casting (conversão)
	- Era necessário converter o objeto manualmente sempre que fosse retirá-lo da coleção em questão.
O exemplo abaixo mostra como funcionava antes da implementação dos generics

```java
List lista = new ArrayList(); // <-- Não dizemos quais tipos `lista` deve receber
lista.add("Olá"); // <-- Adicionamos uma String (permitido)
lista.add(123); // <-- Adicionamos um Integer (também permitido)

String texto = (String) lista.get(0); // <-- Casting explícito

String numero = (String) lista.get(1); // <-- ERRO
// A forma correta de fazer casting aqui é com String.valueOf(lista.get(1));

```

# A Solução
Os generics surgem como solução para o problema descrito acima, permitindo a criação de coleções mais robustas e menos suscetíveis a erros.
```java
List<String> novaLista = new ArrayList<>(); // <-- Tipagem explícita

novaLista.add("Olá"); // <-- Permitido
novaLista.add(123); // <-- NÃO permitido (tipo incompatível) 

String novoTexto = novaLista.get(0); // <-- Não requer mais casting ;))

```

> [!note]
> Na parte direita da nossa declaração `new ArrayList<>()`, não precisamos colocar explicitamente `<String>`, pois o compilador infere isso pelo que foi definido na esquerda (type inference).
> O operador `<>` vazio que usamos na direita é chamado de "diamond operator".
