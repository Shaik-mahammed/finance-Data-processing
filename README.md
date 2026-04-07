# 📌 Finance Dashboard Backend System

## 📖 Description

This project is a backend system developed using Spring Boot to manage financial records and user roles with role-based access control. It provides REST APIs for handling financial transactions and generating dashboard insights such as total income, expenses, and net balance.

---

## 🚀 Features

* User Management (Admin, Analyst, Viewer)
* Role-Based Access Control (RBAC)
* Financial Records CRUD (Create, Read, Update, Delete)
* Filtering records by type and category
* Dashboard APIs:

  * Total Income
  * Total Expenses
  * Net Balance
  * Category-wise summary
  * Recent transactions
* Input Validation and Error Handling

---

## 🛠 Tech Stack

* Java 17
* Spring Boot
* Spring Data JPA
* MySQL
* Maven

---

## ⚙️ Setup Instructions

1. Clone the repository
   git clone https://github.com/Shaik-mahammed/finance-Data-processing.git

2. Navigate to the project folder
   cd finance-dashboard

3. Configure MySQL database in `application.properties`

   spring.datasource.url=jdbc:mysql://localhost:3306/finance_db
   spring.datasource.username=root
   spring.datasource.password=your_password

4. Run the application
   mvn spring-boot:run

---

## 📊 API Overview

### 👤 User APIs

* POST /users → Create user
* GET /users → Get all users
* PUT /users/{id} → Update user
* DELETE /users/{id} → Delete user

---

### 💰 Financial Record APIs

* POST /records → Create record
* GET /records → Get all records
* PUT /records/{id} → Update record
* DELETE /records/{id} → Delete record
* GET /records/filter → Filter records

---

### 📊 Dashboard APIs

* GET /dashboard/summary → Total income, expense, balance
* GET /dashboard/category-summary → Category-wise totals
* GET /dashboard/recent → Recent transactions

---

## 🔐 Role-Based Access

* Viewer → Read-only access
* Analyst → Read access + dashboard insights
* Admin → Full access (CRUD operations + user management)

---

## ⚠️ Notes

* Swagger API documentation is not included.
* Live deployment is not provided; the project runs locally.
* APIs can be tested using Postman.

---

## ⚖️ Trade-offs

* Basic implementation focused on core backend functionality
* Pagination and advanced security (JWT) are not implemented

---

## 🚀 Future Improvements

* Add Swagger documentation
* Implement JWT authentication
* Add pagination and sorting
* Deploy application to cloud
