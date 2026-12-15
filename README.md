```markdown
# Movie Review — Backend API

A RESTful backend service built with Java Spring Boot and MongoDB that serves movie catalog data and handles user review creation and retrieval for the Movie Web frontend.

## Tech Stack
* **Language:** Java 21
* **Framework:** Spring Boot (Spring Web, Spring Data MongoDB)
* **Build Tool:** Maven
* **Database:** MongoDB Atlas

## Features
* Retrieve all movies or fetch individual movie details by IMDb ID
* Create and associate user reviews with specific movies
* Environment-based configuration for database credentials and CORS origins

## Prerequisites
* JDK 17 or 21
* Maven 3.9+ (or use the included `./mvnw` wrapper)
* A MongoDB Atlas cluster
