# Lista de Contatos

Aplicação web simples para cadastro e gerenciamento de contatos, desenvolvida como parte das atividades práticas do curso de Java e Spring Boot da AlgaWorks.

O projeto implementa um CRUD básico usando Spring MVC e Thymeleaf, com as telas renderizadas no servidor.

## Tecnologias usadas

- Java 21
- Spring Boot
- Spring MVC
- Thymeleaf
- Maven
- HTML
- CSS

## Funcionalidades

- Listar contatos
- Cadastrar novo contato
- Editar contato existente
- Atualizar informações de contato
- Remover contato

## Como os dados são armazenados

Os contatos são armazenados em memória, usando uma `ArrayList`.

Isso significa que o projeto ainda não usa banco de dados. Ao reiniciar a aplicação, os dados cadastrados durante a execução são perdidos.

## Rotas principais

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Página inicial |
| GET | `/contatos` | Lista os contatos |
| GET | `/contatos/novo` | Abre o formulário de cadastro |
| POST | `/contatos` | Cadastra um novo contato |
| GET | `/contatos/{id}/editar` | Abre o formulário de edição |
| PUT | `/contatos/{id}` | Atualiza um contato |
| DELETE | `/contatos/{id}` | Remove um contato |

## Como executar o projeto

No terminal, dentro da pasta do projeto, execute:

```bash
./mvnw spring-boot:run
```

No Windows, também é possível usar:

```bash
mvnw.cmd spring-boot:run
```

Depois acesse no navegador:

```text
http://localhost:8080
```

## Observação

Este projeto foi desenvolvido como parte das atividades práticas do curso da AlgaWorks, com foco em aprendizado e prática dos fundamentos de uma aplicação web com Java, Spring Boot, Spring MVC e Thymeleaf.