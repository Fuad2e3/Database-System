<div align="center">

# 💹 Investment Management System (IMS)
### **Desktop Financial Portfolio & MySQL Relational Persistence Engine**

[![Platform](https://img.shields.io/badge/Platform-Desktop_JavaFX-blue?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjfx.io/)
[![Language](https://img.shields.io/badge/Language-Java_22-ED8B00?style=for-the-badge&logo=java&logoColor=white)](https://www.oracle.com/java/)
[![Database](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Build](https://img.shields.io/badge/Build-Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**Empowering investors with transactional portfolio tracking, profit calculation, and secure database persistence.**

---

[Explore Features](#-key-features) • [Project Structure](#-project-structure) • [Tech Stack](#-tech-stack) • [Database Setup](#-getting-started)

</div>

---

## 📖 Overview
The **Investment Management System (IMS)** is an enterprise desktop financial tracking application engineered using **JavaFX 22** and **MySQL**. Developed by **Softece** as part of the Database Systems curriculum at **Green University of Bangladesh**, it provides an intuitive graphical interface for registering client portfolios, tracking capital injections, calculating compounded return on investments (ROI), and persisting financial records.

---

## ✨ Key Features

- 👤 **Client Registration:** Secure onboarding with automated unique registration numbers and profile management.
- 💰 **Deposit & Withdrawal Ledger:** Real-time capital balance adjustments with transactional integrity.
- 📈 **Yield & ROI Calculator:** Interactive simulations predicting compound profits across customized investment horizons.
- 🗄️ **Relational MySQL Persistence:** ACID-compliant tables handling client transactions and audit histories.
- 🎨 **Material Design Desktop UI:** Modern components powered by JavaFX and JFoenix styling tokens.

---

## 📁 Project Structure

```text
Database-System/
├── src/main/java/com/softece/ims/
│   ├── DatabaseConnector.java  # JDBC Connection pooling & credentials
│   ├── DatabaseQuery.java      # Parameterized SQL CRUD queries
│   ├── Investment.java         # Financial portfolio model
│   ├── Main.java               # JavaFX Application launch cycle
│   ├── MainController.java     # Event handling & UI view dispatchers
│   ├── ProfitCalculator.java   # Financial compound formulas
│   └── User.java               # Client account model
├── src/main/resources/com/softece/ims/
│   └── main.fxml               # JavaFX declarative XML layout
├── pom.xml                     # Maven dependencies & plugins
├── mvnw                        # Maven wrapper script
└── README.md                   # System documentation
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Java 22 (OpenJDK) | Core object-oriented business logic |
| **GUI Framework** | JavaFX 22 + JFoenix | Responsive desktop interface with Material Design |
| **Database** | MySQL 8.x | Relational ACID database with JDBC connectivity |
| **Build System** | Apache Maven (mvnw) | Automated dependency management |

---

## 🚀 Getting Started

### 1. Database Initialization
Execute the following schema in your MySQL instance:
```sql
CREATE DATABASE InversmentManagementSystem;
USE InversmentManagementSystem;

CREATE TABLE registration (
    id INT AUTO_INCREMENT PRIMARY KEY,
    regNumber INT NOT NULL,
    name VARCHAR(255) NOT NULL
);
```

### 2. Configure Credentials
Update [`DatabaseConnector.java`](file:///c:/Users/fuadk/Documents/GitHub/DEMO/Database-System/src/main/java/com/softece/ims/DatabaseConnector.java) with your MySQL connection credentials.

### 3. Run Application
```bash
./mvnw clean javafx:run
```

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.

<div align="center">

**Developed with ❤️ by Fuad**  
*Developed by Softece*  
*Database System | Green University of Bangladesh*

</div>
