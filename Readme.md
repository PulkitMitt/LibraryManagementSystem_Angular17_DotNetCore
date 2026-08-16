# 📚 Library Management System

A modern **Library Management System** designed to simplify and automate the complete process of managing books, students, orders, returns, fines, and user access.

The application provides two dedicated panels — **Student Panel** and **Admin Panel** — with role-based access and functionality.

---

## ✨ Features

### 🎓 Student Panel

The Student Panel allows students to easily browse available books and keep track of their issued books.

#### 📖 1. View All Available Books

Students can:

* Browse all available books in the library.
* View book details.
* Check book availability.
* Place an order/request for an available book.

#### 📦 2. View My Ordered Books

Students can view complete details of their issued/ordered books, including:

* 📅 Order/Issue Date
* 📚 Book Details
* 📌 Current Order Status
* 💰 Applicable Fine
* 🔄 Return Status
* Other relevant issue/return information

### 💰 Fine Calculation

The system automatically calculates fines for overdue books.

> **Fine = ₹50 per day after the first 10 days of issue**

For example:

```text
Book Issue Date : 1st August
Allowed Period  : 10 Days
Fine Starts     : 11th August
Daily Fine      : ₹50
```

If a book is returned 3 days after the allowed period:

```text
Fine = 3 × ₹50
     = ₹150
```

This helps maintain a transparent and consistent fine calculation process.

---

# 🛡️ Admin Panel

The Admin Panel provides complete control over the library management system.

Administrators have access to all major library operations and management features.

### 📚 1. Manage Books

Admins can:

* View all books.
* Manage library book records.
* Monitor book availability.
* Track issued and available books.

### 👤 2. User Management

Admins can manage student access to the system.

Features include:

* View registered users.
* Block users from logging in.
* Unblock previously blocked users.
* Manage user access and account status.

### 📧 3. Pending Return Notifications

Admins can identify books that are pending for return and send email notifications to users with pending returns.

This helps ensure that overdue books are returned on time and reduces unnecessary delays.

### 💰 4. Fine Collection

Admins can:

* View applicable fines.
* Collect fines from students.
* Track fine-related information.
* Manage overdue book penalties.

### 📋 5. Order Management

Admins can view and manage different types of book orders, including:

* 📌 Pending Orders
* 📖 Issued Books
* 🔄 Pending Returns
* ✅ Returned Books
* Other order-related information

---

# 🔐 Role-Based Access

The system follows a role-based access approach.

| Feature                     | Student | Admin |
| --------------------------- | :-----: | :---: |
| View Available Books        |    ✅    |   ✅   |
| View Own Ordered Books      |    ✅    |   ✅   |
| Place Book Order            |    ✅    |   ✅   |
| View All Users              |    ❌    |   ✅   |
| Block / Unblock Users       |    ❌    |   ✅   |
| View Pending Returns        |    ❌    |   ✅   |
| Send Return Reminder Emails |    ❌    |   ✅   |
| Collect Fine                |    ❌    |   ✅   |
| View All Orders             |    ❌    |   ✅   |
| Manage Library Operations   |    ❌    |   ✅   |

---

# 🏗️ Project Architecture

The project is divided into two major parts:

```text
📚 Library Management System
│
├── 🖥️ UI
│   └── Angular Application
│
└── ⚙️ API
    └── .NET Core Web API
```

The **UI** communicates with the **.NET Core API**, which handles business logic, authentication, database operations, book management, order management, users, and fine calculation.

---

# 🛠️ Technology Stack

### Frontend

* 🅰️ Angular
* HTML5
* SCSS
* TypeScript
* Angular Material

### Backend

* ⚙️ ASP.NET Core Web API
* C#
* Entity Framework Core

### Database

* 🗄️ Microsoft SQL Server

### Development Tools

* Visual Studio
* Visual Studio Code
* SQL Server Management Studio
* Git & GitHub
* Postman

---

# 🔄 Application Flow

```text
                    📚 Library Management System
                              │
                 ┌────────────┴────────────┐
                 │                         │
          🎓 Student Panel            🛡️ Admin Panel
                 │                         │
        ┌────────┴────────┐        ┌───────┴────────┐
        │                 │        │                │
   📖 Available       📦 My Orders 📚 Books       👤 Users
      Books                         │                │
                                    │                │
                              📋 Orders         📧 Emails
                                    │                │
                              💰 Fines          🔒 Access
```

---

# 💡 Key Highlights

* 🔐 Role-based access control
* 📚 Centralized book management
* 📦 Book issue and order tracking
* 🔄 Return management
* 💰 Automatic overdue fine calculation
* 📧 Pending-return email notifications
* 👤 User blocking/unblocking
* 📊 Pending and returned order management
* 🖥️ Separate Student and Admin dashboards
* ⚡ Modern Angular-based UI
* 🔗 RESTful .NET Core API

---

# 📌 Fine Policy

The system follows a simple overdue fine policy:

| Period        |    Fine |
| ------------- | ------: |
| First 10 days |      ₹0 |
| After 10 days | ₹50/day |

### Formula

```text
Fine = Number of Overdue Days × ₹50
```

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/PulkitMitt/LibraryManagementSystem_Angular17_DotNetCore.git
```

```bash
cd LibraryManagementSystem_Angular17_DotNetCore
```

---

## 2️⃣ Run the Backend

Navigate to the API project:

```bash
cd API
```

Open the solution/project in **Visual Studio** and configure the database connection according to your local SQL Server environment.

Run the ASP.NET Core API.

---

## 3️⃣ Run the Angular Application

Navigate to the UI project:

```bash
cd UI
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve
```

Then open:

```text
http://localhost:4200
```

---

# 📂 Repository Structure

```text
LibraryManagementSystem_Angular17_DotNetCore/
│
├── 📁 API/
│   ├── Controllers/
│   ├── Models/
│   ├── Services/
│   └── ...
│
├── 📁 UI/
│   ├── src/
│   │   └── app/
│   │       ├── auth/
│   │       ├── books/
│   │       ├── material/
│   │       ├── models/
│   │       ├── shared/
│   │       └── users/
│   ├── angular.json
│   ├── package.json
│   └── ...
│
└── 📄 README.md
```

---

# 🎯 Project Objective

The primary objective of the **Library Management System** is to provide a centralized and user-friendly platform for managing library operations.

It reduces manual work by digitizing:

**Book Management → Book Issuing → Order Tracking → Returns → Fine Collection → User Management**

The system provides students with a simple way to manage their books while giving administrators complete control over library operations.

---

# 👨‍💻 Developer

**Pulkit Mittal**

B.Tech — Computer Science & Information Technology

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

---

> **📚 Manage Books. Track Orders. Simplify Libraries.**
>
> *A complete digital solution for modern library management.*
