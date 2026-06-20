# Real-Time Chat Application

A real-time chat application built using **Spring Boot**, **WebSockets**, and **Thymeleaf**. This project enables users to exchange messages instantly through a web interface without requiring page refreshes.

## Features

* Real-time messaging using WebSockets
* Instant message delivery
* User-friendly chat interface
* Server-side rendering with Thymeleaf
* Spring Boot backend architecture
* Responsive and lightweight design
* Easy to run and extend

## Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring WebSocket
* Spring MVC

### Frontend

* Thymeleaf
* HTML5
* CSS3
* JavaScript

### Build Tool

* Maven

## Project Structure

```text
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── model
│   │   ├── config
│   │   └── ChatApplication.java
│   └── resources
│       ├── templates
│       ├── static
│       └── application.properties
```

## How It Works

1. A user opens the chat application.
2. The browser establishes a WebSocket connection with the server.
3. Messages are sent through the WebSocket endpoint.
4. Spring Boot processes and broadcasts messages to connected users.
5. Thymeleaf renders the chat interface for users.

## Getting Started

### Prerequisites

* Java 17 or above
* Maven
* Spring Tool Suite (STS) / IntelliJ IDEA

### Clone the Repository

```bash
git clone https://github.com/Kishorekorada78/Real-Time-Chat-Application.git
```

### Navigate to Project Directory

```bash
cd Real-Time-Chat-Application
```

### Run the Application

```bash
mvn spring-boot:run
```

### Access the Application

Open your browser and visit:

```text
http://localhost:8080
```

## Learning Outcomes

Through this project, I gained practical experience in:

* Spring Boot application development
* WebSocket communication
* Real-time data exchange
* Thymeleaf template engine
* MVC Architecture
* Maven project management
* Building interactive web applications

## Future Enhancements

* User authentication and authorization
* Private chat functionality
* Chat rooms
* Message persistence using MySQL
* Online/offline user status
* Docker deployment

## Author

**Korada Kishore**

Backend Java Developer

GitHub: https://github.com/Kishorekorada78
