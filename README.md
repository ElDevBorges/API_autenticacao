# API de Autenticação

API REST de autenticação e autorização construída com Java 21 e Spring Boot,
usando Spring Security e tokens JWT.

## Funcionalidades

- Cadastro e login de usuários
- Autenticação stateless com JWT (filtro próprio de validação)
- Perfis de acesso (roles) e rotas administrativas protegidas
- Logout com blacklist de tokens usando Redis
- Redefinição de senha
- Validação de dados de entrada e DTOs de requisição/resposta

## Tecnologias

- Java 21, Spring Boot, Spring Security
- Spring Data JPA + PostgreSQL
- Redis (blacklist de tokens)
- Lombok, Maven, Docker e Docker Compose

## Como executar

Pré-requisitos: Docker e Docker Compose.

1. Copie `.env.example` para `.env` e ajuste as variáveis.
2. Suba os serviços: `docker compose up --build`
3. A API fica disponível em `http://localhost:8080`.

## Estrutura

- `configuration/security` — configuração do Spring Security
- `configuration/filter` — filtro de autenticação JWT
- `controller` — endpoints de autenticação e administração
- `model/services` — regras de negócio (usuário, JWT, logout, blacklist)
- `model/entities` e `model/repository` — entidades JPA e repositórios
