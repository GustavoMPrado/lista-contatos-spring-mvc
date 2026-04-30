# Contact List

A simple contact management web application built with Java and Spring Boot during the AlgaWorks course.

The goal of this project was to practice the basics of a server-side web application using Spring MVC and Thymeleaf.

## Technologies

- Java 21
- Spring Boot
- Spring MVC
- Thymeleaf
- Maven
- HTML
- CSS

## Features

- List contacts
- Add a new contact
- Edit an existing contact
- Update contact information
- Delete a contact

## Data storage

This project stores contacts in memory using an `ArrayList`.

There is no database in this version. Any contact added while the application is running will be lost when the application restarts.

## Main routes

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/contatos` | Lists contacts |
| GET | `/contatos/novo` | Opens the contact form |
| POST | `/contatos` | Creates a new contact |
| GET | `/contatos/{id}/editar` | Opens the edit form |
| PUT | `/contatos/{id}` | Updates a contact |
| DELETE | `/contatos/{id}` | Deletes a contact |

## Running locally

Inside the project folder, run:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Then open:

```text
http://localhost:8080
```

## Notes

This is a study project from the AlgaWorks course. It helped me practice Java, Spring Boot, Spring MVC, Thymeleaf and the basic flow of a CRUD web application.