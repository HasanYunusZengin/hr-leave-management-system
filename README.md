# hr-leave-management-system
A lightweight, role-based HR and Leave Management System built with C# Minimal API, Dapper, SQLite, and Vanilla JS. Features custom multi-date selection and comprehensive audit logging.

 # 🏢 HR & Leave Management System

A lightweight, high-performance Human Resources and Leave Management automation system built with modern .NET technologies and a pure Vanilla JS frontend. This project was developed as a comprehensive summer practice/internship project to solve real-world enterprise workflow challenges.

## ✨ Key Features
* **Role-Based Access Control (RBAC):** Strict horizontal and vertical security boundaries across three tiers: `SuperAdmin`, `Yonetici` (Manager), and `Personel` (Employee).
* **Zero-Trust Registration:** All new registrations are automatically quarantined with a "Pending" status until manually approved and assigned a department by an administrator.
* **Custom Vanilla JS Calendar Engine:** A built-from-scratch, dependency-free multi-date selection calendar allowing employees to pick non-consecutive days for leave requests.
* **State Machine Workflow:** Automated mathematical deduction of leave balances upon manager approval, eliminating human error.
* **Enterprise Audit Trail:** A tamper-proof `SystemLogs` table tracking every critical action (login, create, delete, approve) visible ONLY to the SuperAdmin.

## 🛠️ Tech Stack
* **Backend:** C# .NET 8 (Minimal API Architecture for maximum performance)
* **Database:** SQLite (Serverless, portable)
* **ORM:** Dapper (Micro-ORM for lightning-fast queries)
* **Security:** SHA-256 password hashing & parameterized SQL queries (SQL Injection protection)
* **Frontend:** HTML5, CSS3, Vanilla JS (Zero external libraries/frameworks)

## 🚀 How to Run
1. Clone the repository.
2. Open the terminal in the project directory.
3. Run `dotnet run`.
4. Open `index.html` in any modern web browser.
*(The SQLite database `sirket.db` and necessary tables will be auto-generated upon the first launch).*
