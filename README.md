# Expense Tracker

A full-stack expense tracker built with Spring Boot, MySQL, and a simple HTML/CSS/JavaScript frontend. The app lets users register, log in, add income or expense transactions, view their balance summary, and delete transactions.

## Demo

### Register Page

![Register Page](Screenshots/Register.png)

### Login Page

![Login Page](Screenshots/Login.png)

### Home Page

![Home Page](Screenshots/Home.png)

## Features

- User registration with unique username and email
- User login
- Add income and expense transactions
- View total balance, total income, and total expenses
- List transaction history with date, description, and amount
- Delete transactions
- MySQL persistence using Spring Data JPA
- Static frontend using HTML, CSS, and JavaScript

## Tech Stack

**Backend**

- Java 17
- Spring Boot 3.5.4
- Spring Web
- Spring Data JPA
- MySQL
- Lombok
- Maven

**Frontend**

- HTML
- CSS
- JavaScript

## Project Structure

```text
Expense-Tracker-main/
|-- Expense-Tracker-Frontend/
|   |-- expense_tracker.html
|   |-- login.html
|   |-- register.html
|   |-- script.js
|   `-- styles.css
|-- Screenshots/
|   |-- Home.png
|   |-- Login.png
|   `-- Register.png
|-- src/
|   |-- main/
|   |   |-- java/com/example/Expense/Tracker/
|   |   |   |-- controller/
|   |   |   |-- model/
|   |   |   |-- repository/
|   |   |   |-- service/
|   |   |   `-- ExpenseTrackerApplication.java
|   |   `-- resources/
|   |       `-- application.properties
|   `-- test/
|-- pom.xml
`-- README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Java 17 or higher
- Maven
- MySQL Server
- A browser

### Database Setup

Create a MySQL database:

```sql
CREATE DATABASE expense_tracker;
```

Update the database credentials in `src/main/resources/application.properties` if needed:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=root
spring.datasource.password=1234
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

### Run the Backend

From the project root, run:

```bash
mvn spring-boot:run
```

The backend will start at:

```text
http://localhost:8080
```

### Run the Frontend

Open the frontend files directly in your browser:

```text
Expense-Tracker-Frontend/register.html
Expense-Tracker-Frontend/login.html
Expense-Tracker-Frontend/expense_tracker.html
```

The frontend sends API requests to:

```text
http://localhost:8080
```

## API Endpoints

### User APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/ExpTrack/register` | Register a new user |
| POST | `/ExpTrack/login` | Log in an existing user |

### Transaction APIs

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/ExpTrack/transactions/{username}` | Add a transaction for a user |
| GET | `/ExpTrack/transactions/{username}` | Get all transactions for a user |
| DELETE | `/ExpTrack/transactions/{username}/{id}` | Delete a transaction by ID |

## Example Requests

### Register User

```json
{
  "username": "sayan",
  "email": "sayan@example.com",
  "password": "password123"
}
```

### Add Transaction

Use a positive amount for income and a negative amount for expenses.

```json
{
  "text": "Salary",
  "amount": 5000,
  "date": "2026-07-24"
}
```

```json
{
  "text": "Groceries",
  "amount": -750,
  "date": "2026-07-24"
}
```

## Notes

- The app uses `spring.jpa.hibernate.ddl-auto=update`, so tables are created or updated automatically when the backend starts.
- The frontend stores the logged-in username in browser `localStorage`.
- Make sure MySQL is running before starting the Spring Boot application.

## Author

Sayan Dey
