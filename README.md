# Trabalhando com Mockito
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Mockito em `UsuarioServiceTest` (`Mockito.mock`, `when`, `verify`) e `UsuarioServiceTest2` (`@Mock` + `MockitoAnnotations.openMocks`)
- Camadas `UsuarioController` → `UsuarioService` → `IUsuarioRepository`

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · JUnit/Mockito · Maven

## Como rodar
O contexto Spring pede PostgreSQL (`teste_automatizado`); os testes de service usam mock:
```bash
./mvnw test
```

## Por onde começar a ler
- [`src/test/java/com/example/aprendendoMockito/service/UsuarioServiceTest.java`](src/test/java/com/example/aprendendoMockito/service/UsuarioServiceTest.java) — testes com `@Mock`
- [`src/test/java/com/example/aprendendoMockito/service/UsuarioServiceTest2.java`](src/test/java/com/example/aprendendoMockito/service/UsuarioServiceTest2.java) — versão com `@Mock`
- [`src/main/java/com/example/aprendendoMockito/service/UsuarioService.java`](src/main/java/com/example/aprendendoMockito/service/UsuarioService.java) — código testado

## O que eu faria diferente hoje
- Usar `@ExtendWith(MockitoExtension.class)` e AssertJ, e testar repositório com Testcontainers.
- Verificar interações (`verify`) além do retorno.
