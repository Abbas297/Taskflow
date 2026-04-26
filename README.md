# ⚡ TaskFlow — Full-Stack Task Management App

A production-ready full-stack web application with:
- **React** (frontend, SPA)
- **Node.js + Express** (backend REST API)
- **PostgreSQL** (database)
- **JWT Auth** (access + refresh token rotation)
- **Google OAuth** (sign in with Google)

---

## 📦 Project Structure

```
taskflow/
├── backend/               # Express REST API
│   ├── config/db.js       # PostgreSQL connection pool
│   ├── middleware/auth.js  # JWT authentication middleware
│   ├── routes/
│   │   ├── auth.js        # Register, Login, Google OAuth, Refresh, Profile
│   │   ├── tasks.js       # Tasks CRUD + filters + bulk actions
│   │   ├── projects.js    # Projects CRUD
│   │   ├── notes.js       # Notes CRUD
│   │   └── dashboard.js   # Stats endpoint
│   ├── server.js          # App entry point
│   ├── .env.example
│   └── package.json
│
├── frontend/              # React SPA
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/       # Login, Register, ProtectedRoute
│   │   │   ├── Layout/     # AppShell, Sidebar, Header
│   │   │   ├── Dashboard/  # Stats, charts, upcoming tasks
│   │   │   ├── Tasks/      # Tasks list + TaskModal
│   │   │   ├── Projects/   # Projects grid + ProjectModal
│   │   │   ├── Notes/      # Notes masonry + NoteModal
│   │   │   └── Profile/    # Profile + password change
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── services/
│   │   │   └── api.js      # Axios + interceptors
│   │   ├── App.jsx
│   │   ├── index.js
│   │   └── index.css
│   ├── .env.example
│   └── package.json
│
└── database/
    └── schema.sql         # PostgreSQL schema with triggers
```

---

## 🚀 Quick Setup

### 1. PostgreSQL Database

```bash
# Create the database
psql -U postgres -c "CREATE DATABASE taskflow;"

# Apply schema
psql -U postgres -d taskflow -f database/schema.sql
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your values (DB password, JWT secrets, Google Client ID)

# Start the API server
npm run dev       # development (with nodemon)
npm start         # production
```

The API runs at **http://localhost:5000**

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Add your Google Client ID in .env

# Start React dev server
npm start
```

The app runs at **http://localhost:3000**

---

## 🔑 Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
|---|---|
| `PORT` | Server port (default: 5000) |
| `DB_HOST` | PostgreSQL host |
| `DB_PORT` | PostgreSQL port |
| `DB_NAME` | Database name |
| `DB_USER` | Database user |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | JWT access token secret (min 64 chars) |
| `JWT_REFRESH_SECRET` | JWT refresh token secret (min 64 chars) |
| `JWT_EXPIRES_IN` | Access token expiry (e.g. `15m`) |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token expiry (e.g. `7d`) |
| `GOOGLE_CLIENT_ID` | Google OAuth Client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth Client Secret |
| `FRONTEND_URL` | Frontend URL for CORS (e.g. `http://localhost:3000`) |
| `BCRYPT_ROUNDS` | Password hashing rounds (default: 12) |

### Frontend (`frontend/.env`)

| Variable | Description |
|---|---|
| `REACT_APP_API_URL` | Backend API URL (leave empty when using proxy) |
| `REACT_APP_GOOGLE_CLIENT_ID` | Google OAuth Client ID |

---

## 🔐 Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a project (or select existing)
3. Go to **APIs & Services → Credentials**
4. Create **OAuth 2.0 Client ID** (Web application)
5. Add authorized origins: `http://localhost:3000`
6. Add authorized redirect URIs: `http://localhost:3000`
7. Copy the **Client ID** to both:
   - `backend/.env` → `GOOGLE_CLIENT_ID`
   - `frontend/.env` → `REACT_APP_GOOGLE_CLIENT_ID`

---

## 🗄️ Database Schema

Tables:
- **users** — accounts (local or Google OAuth)
- **projects** — task groupings with color/icon
- **tasks** — main tasks with status, priority, due date, tags
- **notes** — quick notes with color/pin
- **activity_log** — audit log of user actions
- **refresh_tokens** — secure token storage

---

## 📡 API Endpoints

### Auth
```
POST   /api/auth/register       Register (email/password)
POST   /api/auth/login          Login (email/password)
POST   /api/auth/google         Google OAuth sign-in
POST   /api/auth/refresh        Refresh access token
POST   /api/auth/logout         Logout (revoke refresh token)
GET    /api/auth/me             Get current user
PUT    /api/auth/profile        Update profile
PUT    /api/auth/change-password Change password
```

### Tasks
```
GET    /api/tasks               Get all tasks (with filters)
GET    /api/tasks/:id           Get single task
POST   /api/tasks               Create task
PUT    /api/tasks/:id           Update task
DELETE /api/tasks/:id           Delete task
PATCH  /api/tasks/bulk/status   Bulk status update
```

### Projects
```
GET    /api/projects            Get all projects (with task counts)
POST   /api/projects            Create project
PUT    /api/projects/:id        Update project
DELETE /api/projects/:id        Delete project
```

### Notes
```
GET    /api/notes               Get all notes
POST   /api/notes               Create note
PUT    /api/notes/:id           Update note
DELETE /api/notes/:id           Delete note
```

### Dashboard
```
GET    /api/dashboard/stats     Aggregated stats + upcoming tasks
```

---

## ✨ Features

- 🔐 **Auth**: Email/password + Google OAuth, JWT with refresh token rotation
- 📋 **Tasks**: Create, edit, delete, filter by status/priority/project, search, starred
- 📁 **Projects**: Colour-coded with progress tracking
- 📝 **Notes**: Pinnable, colour-coded sticky notes
- 📊 **Dashboard**: Task stats, completion ring, weekly summary, upcoming tasks, activity log
- 👤 **Profile**: Name, avatar URL, password change
- 📱 **Responsive**: Works on mobile (hamburger sidebar)
- 🔒 **Security**: Helmet, rate limiting, bcrypt, parameterised SQL queries

---

## 🏗️ Production Deployment

1. Set `NODE_ENV=production` in backend `.env`
2. Build the frontend: `cd frontend && npm run build`
3. Serve `frontend/build` via a static server or nginx
4. Use a process manager (PM2) for the backend
5. Set up SSL/TLS termination at the proxy layer

---

## 📄 License

MIT
