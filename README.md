# Virtual Banking System

A web-based banking application developed using Java, Spring Boot and MySQL. The project demonstrates essential banking operations through a browser-based interface, supported by REST APIs and a relational database.

## Overview

The Virtual Banking System provides separate functionality for customers and administrators. Customers can register, access their accounts, manage balances and perform transactions. Administrators can manage customer records and review administrative activity.

The backend follows a layered architecture using Spring Boot, Spring Data JPA and Hibernate, while MySQL handles persistent data storage.

## Features

### Customer Features
- User registration and login
- Account dashboard and balance overview
- Deposit and withdrawal operations
- Fund transfers between accounts
- Transaction history and digital passbook
- Customer profile updates

### Admin Features
- View registered customers
- Search and sort customer records
- Create customer accounts
- Delete eligible customer accounts
- View administrative activity history

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java 17 |
| Backend Framework | Spring Boot |
| Web Layer | Spring MVC / REST APIs |
| ORM | Hibernate |
| Data Access | Spring Data JPA |
| Database | MySQL |
| Frontend | HTML, CSS, JavaScript |
| Build Tool | Maven |
| Version Control | Git |

## Project Structure

```text
VBS/
│
├── src/
│   ├── main/
│   │   ├── java/com/vbs/demo/
│   │   │   ├── controllers/
│   │   │   ├── dto/
│   │   │   ├── models/
│   │   │   ├── repositories/
│   │   │   └── DemoApplication.java
│   │   │
│   │   └── resources/
│   │       ├── static/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## Getting Started

### Prerequisites

Make sure you have installed:

- JDK 17 or later
- MySQL Server
- Git
- Maven (optional, since the project includes Maven Wrapper)

### 1. Clone the Repository

```bash
git clone https://github.com/lokeshLmp/VBS.git
```

```bash
cd VBS
```

### 2. Create the Database

Open MySQL and execute:

```sql
CREATE DATABASE spring444;
```

### 3. Configure Database Connection

Open `src/main/resources/application.properties` and configure your local database credentials.

Example:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/spring444}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8081
```

**Security:** Database credentials should be provided through environment variables and must never be committed to the public repository.

### 4. Run the Application

For Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

For macOS/Linux:

```bash
./mvnw spring-boot:run
```

### 5. Access the Application

Open the following address in your browser:

```text
http://localhost:8081/home.html
```

## Database

The application uses MySQL with Hibernate and Spring Data JPA for database operations.

Main entities:

| Entity | Purpose |
|---|---|
| User | Stores account and user information |
| Transactions | Maintains financial transaction records |
| History | Maintains administrative activity records |

Hibernate manages entity-to-table mapping and database schema updates.

## Core Banking Operations

**Deposits:** Adds funds to a customer's account and records the transaction.

**Withdrawals:** Checks the available balance before processing a withdrawal.

**Fund Transfers:** Transfers funds between customer accounts and maintains transaction records.

**Passbook:** Displays recorded account transactions for review.

## Future Enhancements

- Stronger authentication and authorization
- Secure password hashing
- Improved transaction management
- Automated testing
- Transaction filtering and reporting
- Enhanced validation and exception handling
- Cloud deployment

## Purpose

This project was developed to explore backend development with Java, REST API implementation, relational database integration and the design of banking workflows.

It demonstrates practical application of Spring Boot, Hibernate, MySQL and frontend technologies in a full-stack web application.

## Disclaimer

This is an educational project developed for learning and demonstration purposes. It is not intended for real-world banking operations or production financial transactions.
