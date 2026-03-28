# 💰 Budget Tracker Web Application

## 📌 Overview

The **Budget Tracker** is a secure, user-friendly, and scalable web-based application designed to help users efficiently manage their personal finances. It allows users to track income and expenses, analyze financial data, and generate reports for better financial decision-making.

---

## 🚀 Features

### 🔐 User Authentication

* Secure registration and login system
* Passwords encrypted using **SHA-256 hashing**

### 💸 Income & Expense Management

* Add, edit, and delete transactions
* Categorize income and expenses for better organization

### 📊 Dashboard & Analytics

* Real-time financial summary
* Displays:

  * Total income
  * Total expenses
  * Remaining balance

### 📈 Reporting & Filtering

* Filter transactions by:

  * Date range
  * Categories
* Generate meaningful financial reports

### 📁 Export Functionality

* Export financial data as **CSV files**
* Useful for external analysis and backup

---

## 👥 Target Users

* Students
* Individuals managing personal finances
* Working professionals
* Small organizations needing basic financial tracking

---

## 🏗️ System Architecture

The application follows the **MVC (Model-View-Controller)** architecture:

* **Model** → Database & business logic
* **View** → JSP, HTML, CSS (UI layer)
* **Controller** → Java Servlets handling requests

This ensures:

* Clean code structure
* Easy maintenance
* Scalability

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Java Servlets
* JSP (Java Server Pages)

### Database

* MySQL

### Build Tool

* Maven

---

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/budget-tracker.git
cd budget-tracker
```

### 2. Setup Database

* Open MySQL
* Run the SQL script:

```sql
database_setup.sql
```

### 3. Configure Database Connection

* Update your database credentials in the project (JDBC configuration)

### 4. Build the Project

```bash
mvn clean install
```

### 5. Deploy

* Deploy the generated `.war` file on **Apache Tomcat**

---

## 🎯 Learning Outcomes

This project helps in understanding:

* Object-Oriented Programming (OOP)
* Java Web Development (Servlets & JSP)
* MVC Architecture
* JDBC & Database Integration
* Secure Authentication Systems
* Real-world full-stack development workflow

---

## 📌 Future Enhancements

* Mobile-friendly UI
* Graph-based analytics
* Multi-user collaboration
* Cloud deployment

---

