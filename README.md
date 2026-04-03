# 📋 TaskFlow — Full Stack Task Manager

A full-stack task management application built with **Node.js**, **Express**, **MongoDB**, and **JWT Authentication**.

## 🚀 Features

- **User Authentication** — Register, login, JWT-protected routes
- **Full CRUD** — Create, read, update, delete tasks
- **Filtering & Search** — Filter by status, priority; live search
- **Stats Dashboard** — Visual count of todo / in-progress / completed tasks
- **Responsive UI** — Clean dark-themed frontend (vanilla HTML/CSS/JS)

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcryptjs |
| Validation | express-validator |
| Frontend | Vanilla HTML/CSS/JS |

## 📁 Project Structure

```
task-manager/
├── backend/
│   ├── controllers/
│   │   ├── authController.js
│   │   └── taskController.js
│   ├── middleware/
│   │   └── auth.js
│   ├── models/
│   │   ├── User.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── auth.js
│   │   └── tasks.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
└── frontend/
    └── index.html
```

## ⚙️ Setup & Run

### Prerequisites
- Node.js v18+
- MongoDB (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Backend

```bash
cd backend
cp .env.example .env        # Edit with your MongoDB URI and JWT secret
npm install
npm run dev                 # Starts on http://localhost:5000
```

### Frontend

Open `frontend/index.html` in your browser, or serve it with:

```bash
npx serve frontend
```

## 📡 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login & get JWT |
| GET | `/api/auth/me` | Get current user (protected) |

### Tasks (all protected)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks (filter by status/priority) |
| POST | `/api/tasks` | Create a new task |
| GET | `/api/tasks/:id` | Get a single task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task counts by status |

## 🌱 Environment Variables

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=your_super_secret_key
JWT_EXPIRES_IN=7d
```
