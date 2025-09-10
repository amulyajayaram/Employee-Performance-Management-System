# Employee Performance Management System (EPMS)

The **Employee Performance Management System (EPMS)** is a **web-based application** designed to automate employee task tracking, monitoring, and performance evaluation. It provides transparency, real-time insights, and structured evaluation processes for administrators, evaluators, and employees.  

Built with **PHP, MySQL, HTML, CSS, JavaScript, Bootstrap, and XAMPP**, this system ensures secure, scalable, and efficient employee performance management.

---

##  Features
-  **Role-Based Access Control (RBAC)** → Admin, Employee, and Evaluator roles  
-  **Task Management** → Assign, update, and track employee tasks  
-  **Performance Evaluation** → Based on timeliness, accuracy, efficiency, and quality  
-  **Secure Authentication** → MD5 hashing and session management  
-  **Database Design** → Optimized using normalization & indexing for faster queries  
-  **Reports & Transparency** → Employees and evaluators can track performance metrics  
-  **User-Friendly Interface** → Responsive design with Bootstrap  

---

##  Project Structure
├── src/ # PHP source code (backend & frontend logic)
├── database/ # SQL scripts and phpMyAdmin setup
├── screenshots/ # Output screenshots (UI pages, reports, etc.)
├── docs/ # Project report & documentation
├── requirements.txt # Dependencies
└── README.md # Project overview

---

## ⚙️ Technologies Used
- **Frontend** → HTML, CSS, JavaScript, Bootstrap  
- **Backend** → PHP  
- **Database** → MySQL (via phpMyAdmin)  
- **Server** → Apache (XAMPP)  

---

##  How to Run Locally
1. Install [XAMPP](https://www.apachefriends.org/index.html)  
2. Move the project folder to:  C:/xampp/htdocs/epms
3. Start **Apache** and **MySQL** in XAMPP Control Panel.  
4. Import the database:  
- Open `http://localhost/phpmyadmin`  
- Create a database `epms_db`  
- Import the SQL file from `/database/epms.sql`  
5. Open the project in browser:  
6. Login using the credentials set in the database.

---

##  Results
- Automated task assignment & progress tracking  
- Transparent performance evaluation  
- Secure authentication with MD5 password hashing  
- Real-time progress updates and reports  

---

##  Future Enhancements
-  Hierarchical reporting (Managers → Employees)  
-  Performance-based appraisals & salary recommendations  
-  Mobile app integration  
-  AI-based performance prediction  

---

