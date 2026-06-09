# React Node.js PostgreSQL Google Login

A full-stack Google Authentication application built using React.js, Node.js, Express.js, PostgreSQL, Sequelize ORM, JWT Authentication, and Google OAuth 2.0.

## 🚀 Features

- Google OAuth 2.0 Authentication
- React.js Frontend
- Node.js & Express.js Backend
- PostgreSQL Database
- Sequelize ORM
- JWT Authentication
- User Profile Storage
- Secure API Integration
- Environment Variables Support
- Full Stack Authentication System

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- React Router DOM
- Axios
- Google OAuth React

### Backend
- Node.js
- Express.js
- JWT Authentication
- Google APIs

### Database
- PostgreSQL
- Sequelize ORM

---

## 📁 Project Structure

```bash
project-root/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── .env
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── config/
│   ├── utils/
│   └── .env
│
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/your-username/google-login.git
cd google-login
```

### Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

### Backend Setup

```bash
cd backend

npm install

node index.js
```

---

## 🔐 Environment Variables

### Frontend (.env)

```env
VITE_GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID
```

### Backend (.env)

```env
PORT=8080

DB_URL=postgresql://postgres:password@localhost:5432/google_login

GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID

GOOGLE_CLIENT_SECRET=YOUR_GOOGLE_CLIENT_SECRET

JWT_SECRET=YOUR_SECRET_KEY

JWT_TIMEOUT=7d
```

---

## 🐘 PostgreSQL Setup

Create a PostgreSQL database:

```sql
CREATE DATABASE google_login;
```

Update your database connection string in the backend `.env` file.

---

## 🔑 Google OAuth Setup

1. Open Google Cloud Console.
2. Create OAuth 2.0 Credentials.
3. Add Authorized JavaScript Origins:

```text
http://localhost:5173
```

4. Copy the Client ID and Client Secret.
5. Add them to the environment variables.

---

## 📡 API Endpoint

### Google Authentication

```http
GET /auth/google
```

Response:

```json
{
  "message": "success",
  "token": "jwt_token",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john@gmail.com",
    "image": "profile_image_url"
  }
}
```

---

## 🔒 Security Features

- Google OAuth 2.0 Authentication
- JWT Token Authentication
- Environment Variables
- Secure Backend Validation
- PostgreSQL Data Storage

---

## 💡 Use Cases

- Social Login Applications
- SaaS Authentication
- React Authentication Starter
- Full Stack Authentication Projects
- Google Sign-In Integration
- User Management Systems

---

## 🏷️ GitHub Topics

```
react
nodejs
expressjs
postgresql
sequelize
google-oauth
google-login
jwt-authentication
vite
fullstack
authentication
oauth2
```

---

## 👨‍💻 Author

**Akshay Bhosale**

- React.js Developer
- Node.js Developer
- PostgreSQL Developer
- Full Stack Developer

---

## ⭐ If you found this project useful, please give it a star!