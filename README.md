
🔥 Cyber Computer Quiz System

The **Cyber Computer Quiz System** is a dynamic web-based application developed using **PHP and MySQL**, designed to assess users’ knowledge in computer and cyber-related topics. Built and deployed using **XAMPP**, the system provides a secure authentication mechanism, a timed quiz environment, and an administrative interface for efficient question management and result tracking.

---

## 🚀 Key Features

* 🔐 Secure **user registration and login** system
* ⏱️ **Timed quiz** with a fixed duration of 10 minutes
* 📚 Questions **loaded dynamically from a MySQL database**
* 🛠️ **Admin dashboard** to add, update, and delete quiz questions
* 📊 Automatic **score calculation and storage**
* 👨‍💼 Admin access to **view user performance and scores**
* 📱 Responsive and interactive user interface

---

## 🧑‍💻 Technology Stack

| Layer    | Technology             |
| -------- | ---------------------- |
| Backend  | PHP                    |
| Database | MySQL                  |
| Frontend | HTML, CSS, JavaScript  |
| Server   | XAMPP (Apache & MySQL) |

---

## 🗂️ Project Structure

```
cyber_quiz/
├── admin.php              # Admin dashboard
├── admin_actions.php      # Backend logic for admin operations
├── auth.php               # User authentication & session handling
├── connect.example.php    # Database configuration template
├── connect.php            # Local database configuration (ignored in GitHub)
├── getquestions.php       # API to fetch quiz questions
├── index.php              # Landing page
├── login.php              # User/Admin login interface
├── logout.php             # Session termination
├── quiz.php               # Quiz execution interface
├── save_score.php         # Score processing and storage
├── quiz_db.sql            # Database schema & sample data
├── README.md              # Project documentation
└── .gitignore             # Excludes sensitive & local files
```

---

## ⚙️ Application Workflow

1. Users register and log in securely.
2. Quiz questions are retrieved dynamically from the database.
3. The quiz runs under a predefined time limit.
4. Scores are calculated automatically upon submission.
5. Results are stored and displayed for users.
6. Administrators manage questions and monitor user performance.

---

## 📌 Use Cases

* Academic mini-projects
* Web application development practice
* PHP–MySQL integration learning
* Online assessment system prototype
* Cyber/computer-based knowledge evaluation

---

## 🔐 Security & Best Practices

* Sensitive database credentials are excluded using `.gitignore`
* Session-based authentication ensures secure access
* Separate admin and user roles implemented

---

## 👨‍💻 Author

**Developed by: S.Rohith
**Project Type:** Academic / Educational
**Institution:** SRM MCET

---

