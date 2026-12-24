# First Spring Boot Web App (Exercise 16 — Task 1)

Laboratory project for **Vistula University** (Akademia Finansów i Biznesu Vistula) covering the fundamentals of building a Spring Boot web application with MVC and Thymeleaf.

## Overview
- **Home endpoint (`/`)**: `HelloController` with `@GetMapping("/")` and `@ResponseBody` returning plain text.
- **Personalized greeting (`/greeting`)**: `@Controller` with `@GetMapping("/greeting")`, `@RequestParam`, and `Model` rendering `greeting.html` with a static image (`faworki.jpg`).

## Tech Stack
- Java & Spring Boot (Maven)
- Spring Web (Spring MVC)
- Thymeleaf

## Running the Application
1. Clone the repository and open `project-task1-java-spring` in IntelliJ IDEA.
2. Reload Maven dependencies (`pom.xml`).
3. Run `FirstProjectJavaSpringApplication`.

## Useful URLs (when running on `localhost:8080`)
- Home page: `http://localhost:8080/`
- Greeting page: `http://localhost:8080/greeting`
- Personalized greeting: `http://localhost:8080/greeting?name=Nargiz`

## Screenshots

### Home page
![Home page](hello.png)

### Personalized greeting
![Personalized greeting](greeting.png)
