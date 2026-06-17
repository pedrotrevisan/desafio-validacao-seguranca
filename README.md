# Desafio Validação e Segurança

Projeto desenvolvido como desafio do curso **Java Spring Expert** da [DevSuperior](https://devsuperior.com.br), aplicando validação customizada com Bean Validation e controle de acesso com Spring Security e OAuth2/JWT.

## Sobre o projeto

API REST do sistema DSCatalog com validações customizadas de dados, autenticação via OAuth2 com JWT e controle de acesso por perfil de usuário (OPERATOR e ADMIN).

## Funcionalidades

- ✅ Validação customizada de CPF único por usuário
- ✅ Validação de senha com critérios específicos
- ✅ Login com retorno de token JWT
- ✅ Controle de acesso por perfil de usuário
- ✅ Endpoint `/users/me` retorna dados do usuário logado
- ✅ Tratamento de exceções com respostas HTTP customizadas (422 para validação)

## Tecnologias utilizadas

- Java
- Spring Boot 3
- Spring Data JPA
- Spring Security
- OAuth2 Authorization Server
- JWT (JSON Web Token)
- Bean Validation
- H2 Database
- Maven

## Como executar

```bash
git clone https://github.com/pedrotrevisan/desafio-validacao-seguranca.git
cd desafio-validacao-seguranca
./mvnw spring-boot:run
```

## Autor

**Pedro Henrique Trevisan**

[![GitHub](https://img.shields.io/badge/GitHub-pedrotrevisan-black)](https://github.com/pedrotrevisan)
