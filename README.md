# Spring Boot Web Starter

Aplicação web inicial desenvolvida em **Java 17** com **Spring Boot**, **Thymeleaf**, **Spring Data JPA** e banco de dados **H2** em memória.

## Tecnologias utilizadas

- **Java 17**
- **Spring Boot 3.3.4** (Web, Thymeleaf e Data JPA)
- **H2 Database** (em memória, com console web habilitado)
- **Maven**

## Estrutura do projeto

```text
.
├── pom.xml
└── src
    ├── main
    │   ├── java/com/seuprojeto/minhaaplicacaoweb
    │   │   ├── HomeController.java
    │   │   └── MinhaAplicacaoWebApplication.java
    │   └── resources
    │       ├── application.properties
    │       └── templates/index.html
    └── test/java/com/seuprojeto/minhaaplicacaoweb
        └── MinhaAplicacaoWebApplicationTests.java
```

## Como executar localmente

**Pré-requisitos:** Java 17+ e Maven instalados.

1. Clone o repositório:
   ```bash
   git clone https://github.com/C12V/spring-boot-web-starter.git
   cd spring-boot-web-starter
   ```
2. Execute os testes:
   ```bash
   mvn test
   ```
3. Inicie a aplicação:
   ```bash
   mvn spring-boot:run
   ```
4. Acesse no navegador:
   - Aplicação web: http://localhost:8080
   - Console H2: http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:testdb`, usuário: `sa`, senha vazia)