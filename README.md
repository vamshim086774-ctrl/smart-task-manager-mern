# Smart Task Manager (MERN)

A full-stack task management app built with MongoDB, Express, React and Node.js.

## Features
- Register and log in with JWT authentication
- Create, view, edit and delete personal tasks
- Task priorities: Low, Medium, High
- Task statuses: Pending, In Progress, Completed
- Due dates, search, status filters and dashboard summaries
- Responsive interface

## Requirements
- Node.js 18+
- MongoDB local installation or MongoDB Atlas account
- npm

## 1. Configure the backend
```bash
cd backend
cp .env.example .env
```
Edit `backend/.env` and set:
- `MONGO_URI` to your MongoDB connection string
- `JWT_SECRET` to a long random secret
- `PORT` (default 5000)

Install and start:
```bash
npm install
npm run dev
```
The API runs at `http://localhost:5000`.

## 2. Configure the frontend
Open a second terminal:
```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```
Open the URL printed by Vite (normally `http://localhost:5173`).

## 3. Create an account
Register from the app. Then sign in and start adding tasks. Each user can access only their own tasks.

## API overview
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create account |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/tasks` | List current user's tasks |
| POST | `/api/tasks` | Create task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |
| GET | `/api/health` | Health check |

Protected task and `/me` routes require `Authorization: Bearer <token>`.

## GitHub upload
1. Extract this ZIP.
2. Open a terminal in the extracted `SmartTaskManager` folder.
3. Run:
```bash
git init
git add .
git commit -m "Initial Smart Task Manager MERN project"
```
4. Create an empty repository on GitHub, then connect and push:
```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/SmartTaskManager.git
git push -u origin main
```

## Important
- Do not commit `.env` files or real secrets. They are ignored by `.gitignore`.
- This project is a starter implementation. For public production deployment, add rate limiting, email verification, password reset, stronger monitoring and HTTPS.
