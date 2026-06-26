# OneCore

OneCore is an Employee management platform built with a React + Vite frontend and a Node.js + Express backend. It supports admin and employee workflows for attendance, leave management, payslip generation, profile management, and employee administration.

## 🚀 Key Features

### Admin Features

- Admin login and session authentication
- Employee management
  - Add new employees
  - Edit employee details
  - Soft delete employees
- Dashboard metrics
  - Total employees
  - Today’s attendance count
  - Pending leave requests
  - Department overview
- Leave management
  - View all leave requests
  - Approve / reject / manage leave status
- Payslip management
  - Create payslips for employees
  - View all payslips

### Employee Features

- Employee login and session management
- Attendance tracking
  - Check in
  - Check out
  - Automatic working hours calculation
- Leave application
  - Submit leave requests with future date validation
  - View leave history and status
- Payslip view
  - Access generated payslips
  - Print payslips by ID
- Profile management
  - View profile details
  - Update profile bio
  - Change password
- Personalized dashboard
  - Employee attendance summary
  - Pending leave count
  - Latest payslip preview

## 🧱 Technology Stack

### Backend

- Node.js + Express
- MongoDB via Mongoose
- JSON Web Tokens (JWT) for auth
- bcrypt for password hashing
- dotenv for environment variables
- cors for cross-origin requests
- multer for request parsing
- inngest for event-based workflows
- nodemon for development auto-reload

### Frontend

- React
- Vite
- Tailwind CSS
- React Router
- Axios
- react-hot-toast
- lucide-react icons
- date-fns for date utilities

## 📁 Project Structure

### Backend

- `backend/server.js` — Express server and route registration
- `backend/config/db.js` — MongoDB connection logic
- `backend/routes/` — API route definitions for auth, employees, profile, attendance, leave, payslips, and dashboard
- `backend/controllers/` — Business logic and request handlers
- `backend/models/` — Mongoose models for User, Employee, Attendance, LeaveApplication, Payslip
- `backend/middleware/auth.js` — JWT-protected routes and admin guard
- `backend/inngest/` — Event handlers and background workflow integration

### Frontend

- `frontend/src/App.jsx` — Application routes and layout
- `frontend/src/api/axios.js` — Axios client configuration
- `frontend/src/pages/` — Page views for dashboard, employees, attendance, leave, payslips, settings, and login
- `frontend/src/components/` — Reusable UI components and forms
- `frontend/src/context/AuthContext.jsx` — Authentication state management
- `frontend/src/assets/assets.jsx` — Shared UI data and constants

```
OneCore/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── controllers/
│   │
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── models/
│   │
│   ├── routes/
│   │
│   ├── inngest/
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── public/
│   │
│   ├── src/
│   │   ├── api/
│   │   │   └── axios.js
│   │   │
│   │   ├── assets/
│   │   │
│   │   ├── components/
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   │
│   │   ├── pages/
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── .gitignore
├── README.md
└── package-lock.json
```



## ⚙️ How It Works

### Backend Flow

1. The frontend sends HTTP requests to Express API endpoints under `/api/*`.
2. `auth.js` middleware verifies JWT tokens on protected routes.
3. The backend reads and writes data to MongoDB using Mongoose models.
4. Admin operations such as employee creation, payslip generation, and leave approval are routed through admin-specific controllers.
5. Employee-specific data like attendance, leave history, and payslips are filtered by the authenticated user’s `userId`.
6. Event-driven notifications and processing use Inngest for background workflows.

### Frontend Flow

1. Users navigate to `/login/admin` or `/login/employee`.
2. The login form posts credentials to `/api/auth/login`.
3. After successful authentication, a JWT token is stored and used on future API requests.
4. Protected pages load an authenticated user session and render either an admin dashboard or employee dashboard.
5. UI actions such as adding employees, clocking attendance, applying leave, and generating payslips use Axios to call backend APIs.
6. The app uses Tailwind CSS for responsive UI and React Router for page navigation.

## 🛠️ Setup Instructions

### Backend

1. Open a terminal in `backend/`
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file with:

```env
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<your-jwt-secret>
```

4. Start the backend server:

```bash
npm run server
```

### Frontend

1. Open a terminal in `frontend/`
2. Install dependencies:

```bash
npm install
```

3. Start the frontend:

```bash
npm run dev
```

### Default URLs

- Frontend: `http://localhost:5173` (default Vite port)
- Backend: `http://localhost:4000`

## 🔐 Authentication

- Auth endpoint: `POST /api/auth/login`
- Session endpoint: `GET /api/auth/session`
- Protected endpoints require header: `Authorization: Bearer <token>`
- Password hashing: `bcrypt`
- Token expiry: 7 days