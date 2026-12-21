# Personal Expense Tracker

**Team Name:** Runtime-Rebel
**Project Type:** Java Group Project
**Team Size:** 3 Members
**Java Version:** Java 17 or Later
**Project Status:** Planning Stage
**Submission Date:** 30 December 2026

---

## 1. Problem Statement

Students receive money from their parents or other sources to manage their daily expenses. However, many students do not maintain proper records of their spending. They spend money on food, travel, shopping, college needs, and other activities without knowing how much they spend in total.

This makes it difficult to manage monthly expenses, control unnecessary spending, and save money. Students may also exceed their planned budgets without realizing it.

The Personal Expense Tracker is a Java application designed to solve this problem by providing a simple way to record and manage personal expenses. Users will be able to add, edit, and delete expenses, organize them into categories, set monthly budgets, and receive warnings when their spending exceeds the budget.

The application will also generate summaries of expenses by category, month, and payment mode. Data will be stored in CSV files so that users can save their records and access them again whenever they run the application.

## 2. Pain Points

The main problems faced by students while managing personal expenses are:

- Forgetting to record daily expenses.
- Not knowing how much money is spent on different categories.
- Spending more than the planned monthly budget.
- Difficulty calculating total monthly expenses manually.
- Lack of proper expense records for previous months.
- Difficulty identifying unnecessary spending and improving saving habits.

Our project aims to address these problems through a simple and organized expense management application.

## 3. Project Description

The Personal Expense Tracker is a menu-driven Java application that helps users manage their daily spending.

The application will allow users to record expenses with details such as amount, date, category, payment mode, and note. Users will be able to create their own categories and set monthly budgets for each category.

Whenever the spending in a category exceeds its budget, the application will display a warning. Users can also view spending summaries, filter expenses by date range or amount, and analyze their spending habits.

The application will use Java Collections to store expense records dynamically, Streams and lambdas to filter and calculate expenses, enums to represent payment modes, and CSV file handling to save and load data.

The main goal is to make expense management simple, organized, and useful for students.

## 4. Team Members and Responsibilities

The project will be developed by three team members. Each member will be responsible for a separate module, and all members will participate in testing, integration, and final documentation.

| Team Member | Module                              | Planned Responsibilities                                                                                                                                                                 |
| ----------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|             | Front End and Application Flow      | Design the menu-driven console interface, collect user input, display expense records, handle menu options, and connect the interface with the application services.                     |
|             | Expense Management and Budget Logic | Develop the Expense, Category, and Budget classes; implement adding, editing, and deleting expenses; manage categories; set monthly budgets; and implement budget warning functionality. |
|             | Data Storage, Reports, and Testing  | Develop CSV file handling, save and load expense records, implement filtering and spending summaries using Streams and lambdas, handle file exceptions, and test the application.        |

### Team Collaboration

- Each member will develop their assigned module.
- The team will discuss the class design and architecture before implementation.
- Modules will be integrated after their individual development and testing.
- GitHub branches and pull requests will be used to manage changes.
- All members will participate in testing, documentation, and the final presentation.
- Each member will explain their own contribution during the project demonstration.

## 5. Planned Deliverables

The following deliverables are planned for the project. They will be prepared and completed during the development process.

| Deliverable         | Planned Description                                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Source Code         | Develop a complete Java application with expense management, category budgets, filtering, reports, and CSV storage.                                                  |
| README.md           | Prepare documentation containing the project overview, problem statement, team members, technologies, features, and instructions to compile and run the application. |
| UML Class Diagram   | Design a class diagram showing the planned classes, interfaces, abstract classes, relationships, and important methods.                                              |
| Project Report      | Prepare a 10–20 page report covering introduction, problem description, design, implementation, testing, results, team contributions, conclusion, and references.    |
| Presentation Slides | Prepare an 8–12 slide presentation explaining the project, problem, architecture, technologies, implementation, and results.                                         |
| Testing             | Prepare test cases to verify expense operations, budget warnings, filtering, summaries, CSV operations, and invalid input handling.                                  |
| GitHub Repository   | Create a shared repository and organize the project source code into packages. Use branches, commits, and pull requests for development.                             |
| Final Release       | Complete implementation, testing, and documentation; merge the final code into the main branch and create the `v1.0` release tag.                                    |
|                     |                                                                                                                                                                      |

### Expected Demo Scenario

The final application should demonstrate the following workflow:

1. Load a month of sample expenses from a CSV file.
2. Display the recorded expenses.
3. Add an expense that exceeds a category budget.
4. Display a budget warning.
5. Generate a spending summary by category.

## 6. Technologies Used

| Technology          | Purpose                                                                                                            |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Java 17+            | Main programming language used to develop the application.                                                         |
| Java Console        | Provides a simple menu-driven interface for user interaction.                                                      |
| OOP Concepts        | Classes, objects, encapsulation, inheritance, and polymorphism are used to organize the application.               |
| Java Collections    | ArrayList, List, Map, and Set are used to store and manage expense records dynamically.                            |
| Streams and Lambdas | Used to filter expenses, calculate totals, and generate spending summaries.                                        |
| Enums               | Used to represent payment modes such as Cash, UPI, Card, and Bank Transfer.                                        |
| Java File I/O       | Used to save and load expense data through CSV files.                                                              |
| Exception Handling  | Used to handle invalid inputs, incorrect dates, invalid amounts, and file errors without crashing the application. |
| Git and GitHub      | Used for version control, team collaboration, branches, pull requests, and code reviews.                           |
|                     |                                                                                                                    |

### Front End

The initial version of the application will use a menu-driven Java console interface.

Example menu:

```text
===== PERSONAL EXPENSE TRACKER =====

1. Add Expense
2. View Expenses
3. Edit Expense
4. Delete Expense
5. Manage Categories
6. Set Monthly Budget
7. View Budget Status
8. Generate Spending Summary
9. Filter Expenses
10. Save to CSV
11. Load from CSV
0. Exit

Enter your choice:
```

The console interface is selected because it is simple to develop and suitable for the initial project requirements.

JavaFX may be added later as an optional enhancement to provide a graphical interface and charts.

## 7. Java Design Patterns Used

Design patterns will be used to keep the application organized and make the code easier to maintain.

| Design Pattern              | Planned Application                        | Purpose                                                                                  |
| --------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------- |
| Repository Pattern          | ExpenseRepository and CsvExpenseRepository | Separates data storage operations from business logic.                                   |
| Strategy Pattern (Optional) | Different report generation approaches     | Allows different report types to be implemented independently if required.               |
| Factory Pattern (Optional)  | ExpenseFactory                             | Provides a centralized way to create expense objects if object creation becomes complex. |

The Repository Pattern will be the main design pattern used in the project. Optional patterns will be considered only if they are useful for the final design.

## 8. SOLID Principles Used

The SOLID principles will guide the design of the application to improve code quality, maintainability, and flexibility.

| Principle                             | Meaning                                                                              | Planned Application                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Single Responsibility Principle (SRP) | A class should have one main responsibility.                                         | Expense will store expense details, BudgetService will manage budget checks, ReportService will generate reports, and CsvExpenseRepository will handle file storage. |
| Open/Closed Principle (OCP)           | Software should be extendable without repeatedly modifying existing code.            | New report types can be added through a common report interface and separate implementations.                                                                        |
| Liskov Substitution Principle (LSP)   | Child classes should work wherever their parent type is expected.                    | Different repository implementations should be usable wherever ExpenseRepository is required.                                                                        |
| Interface Segregation Principle (ISP) | Classes should not be forced to implement unnecessary methods.                       | Separate interfaces such as ExpenseRepository and ReportGenerator will contain only the methods needed for their specific responsibilities.                          |
| Dependency Inversion Principle (DIP)  | High-level logic should depend on abstractions rather than concrete implementations. | ExpenseService will depend on ExpenseRepository instead of directly depending on CSV file handling.                                                                  |

These principles will be applied during the design and implementation of the project.

## 9. Database and Data Storage

The initial project will not use a database because the given requirements specify CSV file storage.

Expense records will be stored in CSV files and loaded into Java Collections when the application starts.

The application will perform filtering, calculations, and report generation using Java. Updated records will be saved back to the CSV files.

Example CSV format:

```csv
id,amount,date,category,paymentMode,note
1,250,2026-12-01,Food,UPI,Lunch
2,100,2026-12-02,Travel,Cash,Bus fare
3,500,2026-12-03,Shopping,Card,Clothes
```

Categories and budgets can also be stored in separate CSV files.

This approach is suitable for the initial version because it does not require an external database or additional setup.

A database such as SQLite or PostgreSQL may be considered as a future enhancement if permitted by the instructor.

## 10. Project Architecture

The application will follow a simple layered architecture. Each layer will have a separate responsibility so that the code remains organized and easier to maintain.

### Architecture Diagram

```text
                  USER
                   |
                   v
        Presentation Layer
             ConsoleUI
                   |
                   v
           Service Layer
      +------------+-------------+
      |            |             |
      v            v             v
 ExpenseService BudgetService ReportService
      |
      v
          Repository Layer
        ExpenseRepository
                   |
                   v
     CsvExpenseRepository
                   |
                   v
           Storage Layer
             CSV Files
```

### Architecture Components

**1. Presentation Layer**

This layer will handle user interaction.

- Display the application menu.
- Collect user input.
- Display expense records and reports.
- Show budget warnings and error messages.

Planned class: `ConsoleUI`

**2. Service Layer**

This layer will contain the main application logic.

- Add, edit, and delete expenses.
- Manage categories and budgets.
- Check budget limits.
- Filter expenses and calculate summaries.

Planned classes: `ExpenseService`, `BudgetService`, `ReportService`

**3. Model Layer**

This layer will represent the data used in the application.

- Store expense details.
- Represent categories and budgets.
- Define payment modes.

Planned classes: `Expense`, `Category`, `Budget`, `PaymentMode`

**4. Repository Layer**

This layer will manage expense data access.

- Save expense records.
- Load expense records.
- Retrieve and manage stored data.

Planned classes: `ExpenseRepository`, `CsvExpenseRepository`

**5. Storage Layer**

This layer will store application data in CSV files so that the records remain available after the application is closed.

### Application Workflow

1. The user selects an option from the console menu.
2. The application collects the required information.
3. The input is validated.
4. ExpenseService processes the request.
5. BudgetService checks whether the category budget has been exceeded.
6. The application displays the result or budget warning.
7. The repository saves the updated data to CSV files.

## 11. Suggested Java Classes and Packages

The project source code will be organized into packages based on their responsibilities.

```text
src/
└── expense_tracker/
    ├── Main.java
    ├── ui/
    │   └── ConsoleUI.java
    ├── model/
    │   ├── Expense.java
    │   ├── Category.java
    │   ├── Budget.java
    │   └── PaymentMode.java
    ├── service/
    │   ├── ExpenseService.java
    │   ├── BudgetService.java
    │   └── ReportService.java
    ├── repository/
    │   ├── ExpenseRepository.java
    │   └── CsvExpenseRepository.java
    ├── exception/
    │   └── InvalidExpenseException.java
    └── report/
        └── ReportGenerator.java
```

### Required OOP Concepts

- **Encapsulation:** Fields will be private and accessed through suitable methods.
- **Inheritance:** A meaningful hierarchy such as an abstract Transaction class with Expense and optional Income subclasses may be used.
- **Polymorphism:** Common parent types or interfaces will support different implementations where needed.
- **Interface:** ExpenseRepository or ReportGenerator will define common operations.
- **Abstract Class:** Transaction can be used as a common abstract type if income tracking is included.
- **Custom Exception:** InvalidExpenseException will handle invalid expense data.

The design will use these concepts where they make sense rather than adding unnecessary classes only to satisfy requirements.

## 12. Mandatory Functional Requirements

The application is planned to support the following features:

- Add, edit, and delete expenses.
- Record amount, date, category, payment mode, and note.
- Create custom expense categories.
- Set monthly budgets for categories.
- Warn users when a category budget is exceeded.
- Generate summaries by category.
- Generate summaries by month.
- Generate summaries by payment mode.
- Filter expenses by date range and amount.
- Save records to CSV files.
- Load records from CSV files.
- Handle invalid inputs without crashing the application.
- Use Java Collections instead of fixed-size arrays.
- Use Streams and lambdas for suitable filtering and summary operations.
- Include inheritance, an interface, an abstract class, and a custom exception.
- Organize Java classes into packages with meaningful names.

## 13. Conclusion

The Personal Expense Tracker is planned as a simple Java application that helps students manage their personal finances by recording expenses, organizing categories, setting monthly budgets, and generating spending summaries.

The project will use Java 17, Object-Oriented Programming, Collections, Streams, lambdas, enums, exception handling, and CSV file handling.

A layered architecture and suitable design patterns will be used to separate user interaction, business logic, data management, and storage. This will make the application easier to develop, test, and maintain.

After completing the basic requirements, the team may consider additional features such as income tracking, recurring expenses, savings management, or JavaFX charts.
