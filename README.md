# 🦕 Dino Discovery Camp Roster

A full-stack web application for managing campers enrolled in Dino Discovery Camp. Built with React, Express, and PostgreSQL.

## ✨ Features

- View enrolled campers with their information
- Edit camper usernames
- Real-time data fetching from PostgreSQL database
- Modern, responsive UI built with shadcn/ui and Tailwind CSS
- RESTful API backend with Express.js

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **shadcn/ui** - UI component library
- **Tailwind CSS** - Styling
- **React Router** - Client-side routing
- **TanStack Query** - Data fetching and caching

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **PostgreSQL** - Database
- **pg** - PostgreSQL client for Node.js
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## 📁 Project Structure

```
dino-camp-roster-frontend-only-main/
├── frontend/          # React frontend application
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── pages/        # Page components
│   │   ├── hooks/        # Custom React hooks
│   │   └── lib/          # Utility functions
│   ├── public/        # Static assets
│   └── package.json
├── backend/          # Express.js backend server
│   ├── server.js     # Main server file
│   └── package.json
├── db/               # Database scripts
│   ├── schema.sql    # Database schema
│   └── seed.sql      # Seed data
└── package.json      # Root package.json with convenience scripts
```

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v18 or higher) - [Install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)
- **npm** (comes with Node.js)
- **PostgreSQL** (v12 or higher) - [Download PostgreSQL](https://www.postgresql.org/download/)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_GIT_URL>
cd dino-camp-roster-frontend-only-main
```

### 2. Install Dependencies

Install dependencies for both frontend and backend:

```bash
# Install root dependencies (if any)
npm install

# Install backend dependencies
cd backend
npm install
cd ..

# Install frontend dependencies
cd frontend
npm install
cd ..
```

### 3. Set Up PostgreSQL Database

#### Create the Database

```bash
createdb dinocamp
```

#### Run Schema and Seed Scripts

From the project root:

```bash
# Create the users table
psql -d dinocamp -f db/schema.sql

# Seed the database with initial data
psql -d dinocamp -f db/seed.sql
```

### 4. Configure Environment Variables

Create a `.env` file in the `backend/` directory:

```bash
cd backend
touch .env
```

Add the following environment variables to `backend/.env`:

```env
PORT=4000
DB_HOST=localhost
DB_PORT=5432
DB_USER=your_postgres_username
DB_PASSWORD=your_postgres_password
DB_NAME=dinocamp
```

**Note:** Replace `your_postgres_username` and `your_postgres_password` with your actual PostgreSQL credentials. On macOS, the default user is often `postgres` or your system username.

### 5. Start the Development Servers

From the **project root**, run:

```bash
npm run dev
```

This will start both:
- **Backend server** on `http://localhost:4000`
- **Frontend dev server** on `http://localhost:5173` (or another port if 5173 is in use)

#### Alternative: Run Servers Separately

If you prefer to run them in separate terminals:

**Terminal 1 - Backend:**
```bash
npm run dev:backend
```

**Terminal 2 - Frontend:**
```bash
npm run dev:frontend
```

### 6. Access the Application

- **Frontend:** Open `http://localhost:5173` (or the port shown in your terminal) in your browser
- **Backend API:** Available at `http://localhost:4000`

## 🔌 API Endpoints

### Health Check
```
GET /health
```
Returns server status and database connection information.

**Response:**
```json
{
  "status": "ok",
  "time": "2026-02-18T16:25:28.187Z",
  "database": "dinocamp"
}
```

### Get All Users
```
GET /users
```
Returns all users from the database.

**Response:**
```json
[
  {
    "id": 1,
    "name": "Alan Grant",
    "email": "alan.grant@example.com"
  },
  ...
]
```

## 🗄️ Database Schema

The `users` table has the following structure:

| Column | Type | Constraints |
|--------|------|-------------|
| id | SERIAL | PRIMARY KEY |
| name | TEXT | NOT NULL |
| email | TEXT | UNIQUE, NOT NULL |

## 📝 Available Scripts

### Root Level
- `npm run dev` - Start both backend and frontend servers
- `npm run dev:backend` - Start only the backend server
- `npm run dev:frontend` - Start only the frontend server

### Backend (`backend/`)
- `npm start` - Start the production server
- `npm run dev` - Start the development server

### Frontend (`frontend/`)
- `npm run dev` - Start the Vite dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm test` - Run tests

## 🧪 Testing

Run frontend tests:

```bash
cd frontend
npm test
```

## 🏗️ Building for Production

### Frontend
```bash
cd frontend
npm run build
```

The production build will be in `frontend/dist/`.

### Backend
The backend is already production-ready. Just ensure your `.env` file is configured correctly and run:

```bash
cd backend
npm start
```

## 🐛 Troubleshooting

### Database Connection Issues

1. **Verify PostgreSQL is running:**
   ```bash
   psql -l
   ```

2. **Check if the database exists:**
   ```bash
   psql -l | grep dinocamp
   ```

3. **Verify your `.env` credentials match your PostgreSQL setup:**
   - Test connection manually: `psql -U your_username -d dinocamp`

### Port Already in Use

If port 4000 or 5173 is already in use:
- Backend: Change `PORT` in `backend/.env`
- Frontend: Vite will automatically try the next available port

### Module Not Found Errors

Ensure you've installed dependencies in both `frontend/` and `backend/` directories:

```bash
cd frontend && npm install && cd ..
cd backend && npm install && cd ..
```

## 📄 License

This project is private and proprietary.

## 🤝 Contributing

This is a private project. For contributions, please contact the project maintainer.

---

**Built with ❤️ for Dino Discovery Camp**
