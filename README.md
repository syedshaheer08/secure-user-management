🔐 Secure Role Based User Management System (Cyber Dark)
---
A secure, cyber-dark themed Role Based Access Control (RBAC) web application built using Flask and SQLite.
This project demonstrates real-world authentication, authorization, and admin-level user management

🚀 Features

🔑 User Registration & Login

🔐 Password Hashing (Werkzeug)

👤 Role Based Access Control (User / Admin)

👑 Admin Panel to View All Users

💾 SQLite Database (Single DB – users.db)

🎨 Cyber Dark UI Theme

🔒 Session Based Authentication

🧠 Project Concept

This application simulates a real company login system where:

Normal users can register and access their dashboard

Admin users can view all registered users

Unauthorized users are restricted from admin pages

This concept is widely used in:

Admin Dashboards

Company Portals

SaaS Applications

Internal Management Systems

🏗️ Project Structure
secure-user-management/
│
├── app.py
├── users.db
├── requirements.txt
├── README.md
│
├── static/
│   └── css/
│       └── style.css
│
└── templates/
    ├── base.html
    ├── login.html
    ├── register.html
    ├── dashboard.html
    └── admin.html

⚙️ Tech Stack

Backend: Python (Flask)

Frontend: HTML, CSS (Cyber Dark Theme)

Database: SQLite

Security: Password Hashing, Sessions

▶️ How to Run the Project
1️⃣ Install dependencies
pip install -r requirements.txt

2️⃣ Run the application
python app.py

3️⃣ Open in browser
http://127.0.0.1:5000

👑 Admin Access

Users are stored in users.db

Admin users can access:

/admin


Normal users attempting admin access will receive:

403 Unauthorized


Admin page acts as a secure database viewer

🔐 Security Implementation

Passwords are never stored in plain text

Passwords are hashed using Werkzeug

Sessions are used for authentication

Role validation protects admin routes

📌 Learning Outcomes

Flask routing and templates

SQLite database integration

Role Based Access Control (RBAC)

Secure authentication practices

Real-world project structuring

💼 Interview Explanation (One-Liner)

“Built a secure role-based user management system using Flask and SQLite with hashed passwords and protected admin access.”

📎 Future Enhancements

Admin can delete users

Admin can change roles dynamically

JWT based authentication

Email verification

Deployment to cloud (Render / Railway)

🧑‍💻 Author
---
SYED SHAHEER S
Cyber Security Student | Aspiring Developer
------
