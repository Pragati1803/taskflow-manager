# TaskFlow - Full Stack Task Management App

A modern MERN stack task management application with JWT authentication, categories, priorities, and a beautiful dark UI.

## Tech Stack

- **Frontend**: React + Vite + Tailwind CSS (deployed on Vercel)
- **Backend**: Node.js + Express.js (deployed on Render)
- **Database**: MongoDB Atlas

---

## 🚀 Quick Start (Local Development)

### 1. Clone the repo
```bash
git clone https://github.com/SagarSuryakantWaghmare/taskflow.git
cd taskflow
```

### 2. Setup Backend

```bash
cd server
npm install

# Create .env file
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
```

Your `server/.env` should look like:
```
PORT=8000
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/TaskFlow
JWT_SECRET=some_long_random_secret_string
NODE_ENV=development
CLIENT_URL=http://localhost:5173
```

Start the server:
```bash
npm run dev     # development (with nodemon)
npm start       # production
```

Server runs at: `http://localhost:8000`

### 3. Setup Frontend

```bash
cd client
npm install

# Create .env file
cp .env.example .env
# Set VITE_API_URL to your backend URL
```

Your `client/.env` should look like:
```
VITE_API_URL=http://localhost:8000/api
```

Start the frontend:
```bash
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

## ☁️ Deployment

### Backend → Render

1. Push your code to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your GitHub repo, set root directory to `server`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add environment variables:
   - `MONGODB_URI` = your MongoDB Atlas connection string
   - `JWT_SECRET` = a long random string
   - `CLIENT_URL` = your Vercel frontend URL
   - `NODE_ENV` = production
   - `PORT` = 10000

### Frontend → Vercel

1. Go to [vercel.com](https://vercel.com) → New Project
2. Connect your GitHub repo, set root directory to `client`
3. Add environment variable:
   - `VITE_API_URL` = your Render backend URL + `/api`  
     e.g. `https://taskflow-backend.onrender.com/api`

---

## API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/profile` | Get current user (protected) |
| POST | `/api/auth/logout` | Logout (protected) |

### Todos
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/todos` | Get all todos (protected) |
| POST | `/api/todos` | Create todo (protected) |
| GET | `/api/todos/:id` | Get single todo (protected) |
| PUT | `/api/todos/:id` | Update todo (protected) |
| DELETE | `/api/todos/:id` | Delete todo (protected) |
| PATCH | `/api/todos/:id/toggle` | Toggle complete (protected) |

### Categories
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/categories` | Get all categories (protected) |
| POST | `/api/categories` | Create category (protected) |
| PUT | `/api/categories/:id` | Update category (protected) |
| DELETE | `/api/categories/:id` | Delete category (protected) |

---

## Bugs Fixed

1. **CORS misconfiguration** — `origin: '*'` with `credentials: true` is invalid; replaced with proper origin whitelist
2. **Wrong entry point in server/vercel.json** — pointed to `index.js` instead of `src/index.js`
3. **Categories route auth crash** — imported `auth` as default but middleware only exports named `protect`
4. **Todo model too strict** — `description` was required with minlength 10; made optional
5. **dueDate validator** — blocked editing existing tasks with past due dates; removed strict validator
6. **Missing `start` script** — `npm start` didn't work for production deployment
7. **No health check route** — added `GET /health` for Render uptime monitoring
8. **Personal branding removed** — removed "Made by Sagar" from footer, cleaned about/privacy/terms pages
