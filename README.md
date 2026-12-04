# Railway Employee Management System

A Java-based desktop application designed to simplify railway employee management through an interactive graphical interface and MySQL database integration.

## Features

1. **Employee Management** – Add, search, and update railway employee records.
2. **Duty Management** – Manage employee duties and attendance.
3. **Daily Work Management** – Record and submit daily work details.
4. **Salary Management** – Access employee salary management functionality.
5. **User Management** – Manage application users and login credentials.
6. **Database Integration** – Store and retrieve employee information using MySQL.
7. **Interactive Interface** – User-friendly graphical interface built with Java Swing.

## Technologies Used

- Java
- Java Swing
- JDBC
- MySQL
- MySQL Connector/J
- IntelliJ IDEA

## Project Structure

```text
Railway-Employee-Management-System/
├── src/
├── db/
├── public/
├── README.md
├── LICENSE
└── .gitignore
```

## Requirements

- Java Development Kit (JDK)
- MySQL Server
- MySQL Connector/J
- IntelliJ IDEA

## Database Setup

1. Install and start MySQL Server.
2. Create a database named `gms`.
3. Import `railway_employee_management.sql` from the `db` folder.
4. Configure the database connection using the following environment variables:

```text
DB_URL=jdbc:mysql://localhost:3306/gms
DB_USER=root
DB_PASSWORD=your_mysql_password
```

Replace `your_mysql_password` with your MySQL password.

## How to Run

1. Clone or download the repository.
2. Open the project in IntelliJ IDEA.
3. Add MySQL Connector/J to the project dependencies.
4. Configure the database connection.
5. Run `SplashForm.java` to launch the application.

## Project Objective

To provide an organized desktop-based solution for railway employee records, duty management, attendance, and salary-related administrative operations.

## Future Enhancements

- Improved dashboard and reporting.
- Advanced employee analytics.
- Enhanced salary slip generation.
- Better user authentication and security.
