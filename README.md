# 📚 Library Management System

A **full-stack Library Management System** built using **Spring Boot, Spring Security, JPA, Thymeleaf, and MySQL**.
This application enables efficient management of books, authors, users, and issue records with **role-based authentication**.

---

## 🚀 Features

### 🔐 Authentication & Authorization

* Secure login system using **Spring Security**
* Role-based access:

  * 👑 **Admin**
  * 👤 **User**

---

### 👑 Admin Capabilities

* ➕ Add / Manage Authors
* ➕ Add / Manage Books
* 📊 View all records
* 👥 Manage Users

---

### 👤 User Capabilities

* 📝 Register & Login
* 📚 View available books
* 📖 Issue books
* 🔄 Return books

---

### 🗄️ Database Management

* Automatic table creation using **Hibernate**
* Entities:

  * Book
  * Author
  * User
  * Role
  * IssueRecord

---

## 🛠️ Tech Stack

| Layer       | Technology                  |
| ----------- | --------------------------- |
| Backend     | Spring Boot                 |
| Security    | Spring Security             |
| ORM         | Spring Data JPA (Hibernate) |
| Frontend    | Thymeleaf                   |
| Database    | MySQL                       |
| Build Tool  | Maven                       |
| Boilerplate | Lombok                      |

---

## 📂 Project Structure

```
src/main/java/com/library/librarymanagementsystem
│
├── config        → Security & App Configurations
├── controller    → MVC Controllers
├── service       → Business Logic
├── repository    → JPA Repositories
├── entity        → Database Entities
├── dto           → Data Transfer Objects
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/library-management-system.git
cd library-management-system
```

---

### 2️⃣ Configure Database

Create database in MySQL:

```sql
CREATE DATABASE library_db;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/library_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 3️⃣ Run the Application

```bash
mvn spring-boot:run
```

OR run via IntelliJ:

```
LibraryManagementSystemApplication.java ▶️
```

---

## 🌐 Access the Application

Open in browser:

```
http://localhost:8080
```

---

## 🔑 Default Credentials

| Role  | Username | Password |
| ----- | -------- | -------- |
| Admin | admin    | admin123 |



---

## 🔮 Future Enhancements

* ✨ Book search & filtering
* 📊 Analytics dashboard
* 📧 Email notifications
* 📱 Responsive UI
* 🔔 Due date reminders

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repo and submit a pull request.

---

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 👨‍💻 Author

**Arman Seth**
📧 [iarmanseth15@gmail.com](mailto:iarmanseth15@gmail.com)

---

## ⭐ Support

If you like this project:

* ⭐ Star this repository
* 🍴 Fork it
* 💬 Share feedback

---

> “A well-managed library is the gateway to knowledge.” 📖
