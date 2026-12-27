# 💬 Community Q&A Forum (Final Project)

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Styled Components](https://img.shields.io/badge/styled--components-DB7093?style=for-the-badge&logo=styled-components&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20bcrypt-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

> **Full-stack MERN Question & Answer forum application** built as a capstone final project (*Baigiamasis darbas*), featuring JWT authentication, RESTful Express 5 + MongoDB backend, and a clean Atomic Design React 19 frontend.

---

## ✨ Key Features

- 🔐 **User Authentication & Profiles** — secure registration and login with `bcrypt` password hashing, JWT tokens, protected routes, and user settings management.
- ❓ **Questions & Answers** — create, browse, filter, and discuss questions with full detail views and nested community answers.
- 🧱 **Atomic Design Frontend** — modular React component architecture organized into `atoms`, `molecules`, and `organisms` with global `styled-components` theming.
- 🗄️ **REST API + MongoDB** — structured MVC backend (`controllers`, `models`, `routes`, `middleware`) powered by Express 5 and Mongoose.

---

## 📁 Project Structure

```text
baigiamasisdarbas/
├── src/                        # React 19 + Vite frontend
│   ├── components/
│   │   ├── atoms/              # Button, Input
│   │   ├── molecules/          # FilterBar, NewQuestionForm, QuestionCard
│   │   └── organisms/          # LoginForm, RegisterForm, QuestionFeed, UserSidebar
│   ├── context/                # AuthContext
│   ├── pages/                  # HomePage, AuthPage, RegisterPage, QuestionDetailPage, SettingsPage
│   └── styles/                 # GlobalStyles
└── server/                     # Express 5 + Mongoose backend
    ├── config/db.js            # MongoDB connection setup
    ├── controllers/            # auth, user, question & answer controllers
    ├── middleware/             # JWT authMiddleware
    ├── models/                 # User, Question & Answer Mongoose schemas
    ├── routes/                 # API route definitions
    └── server.js               # Server entry point
```

---

## 🚀 Quick Start

### 1. Start the Backend API
```bash
cd server
npm install
# Configure MONGO_URI and JWT_SECRET in server/.env
npm run dev
```

### 2. Start the Frontend
```bash
npm install
npm run dev
```
