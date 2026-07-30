# 📚 Library Management System

A modern, full-featured **Library Management System** built with Python Flask, featuring a premium dark-themed web interface with glassmorphism design.

## ✨ Features

- **📊 Dashboard** — Real-time overview with statistics cards, quick actions, and recent activity
- **📖 Books Management** — Add, edit, delete, search books with ISBN, publisher, pricing, and stock tracking
- **🤝 Issue & Return** — Issue books to students, track due dates, process returns with availability management
- **🏢 Publishers** — Manage publisher records with contact info and location
- **🎓 Students** — Student registration and management with ID auto-generation
- **👤 Librarians** — Staff management with shift scheduling
- **🔐 Authentication** — Secure login system with role-based access (Admin / Librarian)
- **🔍 Search** — Real-time client-side search filtering on all data tables

## 🚀 Getting Started

### Prerequisites
- Python 3.8+

### Installation

```bash
# Clone the repository
git clone https://github.com/aryaman0406/BookManger.git
cd BookManger

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
```

The app will be available at **http://localhost:5000**

### Demo Credentials

| Role      | Username    | Password      |
|-----------|-------------|---------------|
| Admin     | `admin`     | `admin123`    |
| Librarian | `librarian` | `password123` |

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Frontend**: HTML5, CSS3 (Dark Glassmorphism Theme), JavaScript
- **Database**: File-based JSON storage (no MongoDB required)
- **Icons**: Font Awesome 6
- **Typography**: Inter (Google Fonts)

## 📁 Project Structure

```
BookManager/
├── app.py                  # Flask application & routes
├── pymongo_connector.py    # File-based data storage engine
├── book_dao.py             # Book data access operations
├── student_dao.py          # Student data access operations
├── librarian_dao.py        # Librarian data access operations
├── publisher_dao.py        # Publisher data access operations
├── issue_dao.py            # Book issue/return operations
├── data.json               # Persistent data storage
├── requirements.txt        # Python dependencies
├── templates/              # Jinja2 HTML templates
│   ├── layout.html         # Base layout with sidebar navigation
│   ├── dashboard.html      # Dashboard with stats & activity
│   ├── login.html          # Authentication page
│   ├── books.html          # Books management
│   ├── students.html       # Students management
│   ├── librarians.html     # Librarians management
│   ├── publishers.html     # Publishers management
│   └── issues.html         # Issue & Return management
└── static/
    └── css/
        └── style.css       # Premium dark theme stylesheet
```

## 📄 License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
