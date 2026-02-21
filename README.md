# 🎵 Groovy

A full-stack music application with user authentication, file uploads, real-time features, and admin controls. Built with **Express**, **MongoDB**, **Socket.IO**, and **React + Vite**.

---

## ⚡ Features

* **User Authentication** with Clerk (`@clerk/express` / `@clerk/clerk-react`)
* **File Uploads** with `express-fileupload`
* **CRUD** operations for users, songs, albums, and stats
* **Admin Panel** for managing content
* **Real-time updates** using Socket.IO
* **Scheduled Cleanup** of temporary files using `node-cron`
* **CORS** configured for frontend-backend communication
* **Production-ready**: Serves frontend from backend build

---

## 🛠️ Tech Stack

### Backend

* **Node.js & Express**
* **MongoDB & Mongoose**
* **Clerk Authentication**
* **Socket.IO**
* **Node-cron** for scheduled tasks
* **express-fileupload** for file handling
* **dotenv** for environment variables

### Frontend

* **React 18**
* **Vite**
* **Tailwind CSS**
* **Radix UI components**
* **Socket.IO Client**
* **Zustand** for state management
* **React Router v6**
* **React Hot Toast** for notifications

---

Backend will start at `http://localhost:5000`.

---

Frontend will start at `http://localhost:3000`.

---

## 📂 API Routes

* `POST /api/auth/...` – Authentication
* `GET/POST /api/users/...` – User management
* `GET/POST /api/songs/...` – Song management
* `GET/POST /api/albums/...` – Album management
* `GET /api/stats/...` – App statistics
* `GET/POST /api/admin/...` – Admin controls

---

## 🔗 Environment Variables

```env
PORT=5000
MONGO_URI=<mongo connection string>
NODE_ENV=production
CLERK_API_KEY=<clerk api key>
CLERK_FRONTEND_API=<clerk frontend api key>
```
