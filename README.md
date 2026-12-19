
# 🛒 Amazon Clone — Full-Stack E-Commerce Application

A full-stack Amazon-inspired e-commerce web application built to demonstrate frontend development, backend architecture, database management, authentication, and REST API integration.

## ✨ Key Features

- Amazon-inspired user interface
- User registration and login
- JWT-based authentication
- Secure password hashing using Argon2
- Dynamic product fetching and search
- Product CRUD operations
- Shopping cart management
- Product quantity and subtotal calculation
- PostgreSQL database integration
- Interactive REST API documentation using Swagger UI
- Environment-based secret key configuration

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT, Argon2 |
| API Documentation | Swagger UI |
| Version Control | Git, GitHub |
| Development Tool | Visual Studio Code |

## 📁 Project Structure

```text
Amazon-Clone/
├── backend/
│   └── app/
│       ├── routes/
│       ├── database.py
│       └── main.py
├── frontend/
│   ├── index.html
│   ├── cart.html
│   ├── script.js
│   └── style.css
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/GautamSharma-DS/Amazon-Clone.git
cd Amazon-Clone
```

### 2. Configure the backend

- Create and activate a Python virtual environment.
- Install the required Python dependencies.
- Set up a PostgreSQL database.
- Create a `.env` file inside the backend directory.
- Configure the database connection according to `database.py`.
- Set a securely generated `JWT_SECRET_KEY`.

Never commit environment files or sensitive credentials.

### 3. Run the backend

```bash
cd backend
python -m uvicorn app.main:app --reload
```

Backend URL: http://127.0.0.1:8000

Swagger UI: http://127.0.0.1:8000/docs

### 4. Run the frontend

Open `frontend/index.html` using the Live Server extension in Visual Studio Code.

## 🎯 Learning Outcomes

- Full-stack application development
- REST API design and integration
- Authentication and password hashing
- Relational database management
- Frontend and backend communication
- Environment variable management
- Git and GitHub version control

This project provides a foundation for building end-to-end Data Science, Machine Learning, and AI-powered applications.

## 👨‍💻 Developer

**Gautam Sharma**

Data Science | Machine Learning | Deep Learning | Generative AI

GitHub: https://github.com/GautamSharma-DS

## 📌 Disclaimer

This project is developed for educational and portfolio purposes only. It is not affiliated with Amazon and is not intended for commercial or production use.

---

⭐ If you find this project useful, consider giving the repository a star.
