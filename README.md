# Frolic Event Management System

A full-stack platform for running a multi-institute college fest. Admins manage institutes, departments, events, registrations, attendance, payments and winners. Students browse events, register their teams and check results.

The project is split into three independent apps:

```
MAIN FROLIC/
├── backend/        Node.js + Express + MongoDB REST API
├── admin-portal/   Admin panel (React + TypeScript + Vite)
└── frontend/       Public portal for participants (React + TypeScript + Vite)
```

## Tech stack

| Layer | Technologies |
|-------|--------------|
| Backend | Node.js, Express 4, Mongoose 7, JWT (`jsonwebtoken`), `bcryptjs`, `express-validator`, `cors`, `dotenv` |
| Frontends | React 18, TypeScript, Vite (SWC), Tailwind CSS, shadcn/ui (Radix UI), React Router, TanStack Query, React Hook Form + Zod, Recharts, Sonner |
| Database | MongoDB (Atlas or local) |

## Features

**Admin portal**
- Dashboard with live totals (institutes, departments, events, groups, participants, winners) and recent activity
- Full CRUD for institutes, departments, events, groups, participants and winners
- Bulk "Mark Attendance" and "Verify Payments" actions on groups
- Participant export to CSV
- JWT-protected routes

**Public portal**
- Landing page with featured events and institutes
- Browse events with search and department filters
- Event detail page with team registration
- Results page showing declared winners (1st, 2nd, 3rd)
- Institutes and departments listings
- User registration and login, plus a personal dashboard of your registrations

## Data model

```
Institute ──< Department ──< Event ──< Group ──< Participant
                               │
                               └──< EventWiseWinner (Sequence 1-3, one Group each)

User (IsAdmin flag) coordinates institutes, departments and events
```

| Model | Key fields |
|-------|------------|
| `User` | UserName, UserPassword (bcrypt hash), EmailAddress, PhoneNumber, IsAdmin |
| `Institute` | InstituteName, InstituteImage, InstituteDescription, InstituteCoordinatorID |
| `Department` | DepartmentName, DepartmentImage, DepartmentDescription, InstituteID, DepartmentCoordinatorID |
| `Event` | EventName, EventTagline, EventImage, EventDescription, Group min/max participants, EventFees, First/Second/Third prize, DepartmentID, coordinator details, EventLocation, MaxGroupsAllowed |
| `Group` | GroupName, EventID, IsPaymentDone, IsPresent |
| `Participant` | ParticipantName, EnrollmentNumber, InstituteName, City, Mobile, Email, IsGroupLeader, GroupID |
| `EventWiseWinner` | EventID, GroupID, Sequence (1, 2 or 3) |

Business rules enforced by the API:
- A group cannot be created once an event reaches `MaxGroupsAllowed`.
- Each event can have only one winner per position, and a group can win only one position per event (unique indexes).

## Prerequisites

- Node.js 18 or newer (the test scripts use the built-in `fetch`)
- npm
- A MongoDB database (a MongoDB Atlas cluster or a local instance)

## Getting started

### 1. Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>
JWT_SECRET=<a-long-random-string>
PORT=5000
FRONTEND_URL=http://localhost:5173
```

Start the server:

```bash
npm start        # node app.js
npm run dev      # nodemon, auto-reload
```

Check it is running: `http://localhost:5000/health`

> If `PORT` is not set, the server falls back to port **6000**. Make sure the `VITE_API_URL` in both frontends points at whichever port you use.

### 2. Admin portal

```bash
cd admin-portal
npm install
```

Create `admin-portal/.env`:

```env
VITE_API_URL=http://localhost:5000
```

```bash
npm run dev
```

### 3. Public frontend

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000
```

```bash
npm run dev
```

Both Vite apps are configured for port **8080**. If you run them together, Vite automatically moves the second one to the next free port (8081). The backend CORS list already allows `localhost` ports 3000, 4173, 5173, 5174, 8080, 8081 and 8082, plus whatever you set in `FRONTEND_URL`.

### 4. Create the first admin user

There is no seed script. Register an account through the API with `IsAdmin` set to true, then sign in to the admin portal with it:

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "UserName": "admin",
    "UserPassword": "choose-a-strong-password",
    "EmailAddress": "admin@frolic.com",
    "PhoneNumber": "9999999999",
    "IsAdmin": true
  }'
```

Regular participants sign up through the public portal's Register page.

## API reference

Base URL: `http://localhost:5000`. Protected routes expect `Authorization: Bearer <token>`. Tokens are issued on login/register and expire after 24 hours.

**Auth**

| Method | Endpoint | Access |
|--------|----------|--------|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Token |

**Institutes** (`/api/institutes`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/` , `/:id` | Public |
| POST | `/` | Admin |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Admin |

**Departments** (`/api/departments`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/` , `/:id` , `/institute/:instituteId` | Public |
| POST | `/` | Logged in |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Admin |

**Events** (`/api/events`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/` , `/:id` , `/department/:departmentId` | Public |
| POST | `/` | Logged in |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Admin |

**Groups** (`/api/groups`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/event/:eventId` , `/:id` | Public |
| GET | `/my-registrations` | Logged in |
| POST | `/event/:eventId` | Logged in |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Logged in |

**Participants** (`/api/participants`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/group/:groupId` , `/:id` | Public |
| POST | `/group/:groupId` | Logged in |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Logged in |

**Winners** (`/api/winners`)

| Method | Endpoint | Access |
|--------|----------|--------|
| GET | `/event/:eventId` , `/:id` | Public |
| POST | `/event/:eventId` | Logged in |
| PUT | `/:id` | Logged in |
| DELETE | `/:id` | Admin |

**Reports and health**

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/summary` | Totals, last-7-days activity, 5 most recent events |
| GET | `/api/events/:eventId/summary` | Groups, participants, paid/present counts, available slots, revenue |
| GET | `/api/institutes/:instituteId/summary` | Departments, events, groups and participants per institute |
| GET | `/health` | Service health check |

## Backend helper scripts

Run from the `backend/` folder with the server and database available:

| Script | Purpose |
|--------|---------|
| `node test-health.js` | Calls `/health` |
| `node test-login.js` | Tries to log in as `admin@frolic.com` / `admin123` (create that user first, or edit the script) |
| `node verify-all-data.js` | Prints record counts across collections |
| `node verify-events.js`, `node verify-users.js` | Inspect events and users in the database |

## Frontend routes

**Public portal:** `/`, `/events`, `/events/:id`, `/results`, `/about`, `/institutes`, `/departments`, `/login`, `/register`, `/dashboard`

**Admin portal:** `/login`, `/` (dashboard), `/institutes`, `/departments`, `/events`, `/groups`, `/participants`, `/winners`, `/settings`

## Security notes before deploying

This project is fine for local development, but address these before going public:

1. **Rotate secrets.** The `.env` files contain a real database connection string and JWT secret. Rotate both, add `.env` to `.gitignore` for every folder, and never commit them.
2. **Lock down admin registration.** `POST /api/auth/register` currently accepts `IsAdmin` from the request body, so anyone can create an admin account. Remove that field from public registration and create admins through a seed script or a protected endpoint.
3. **Enforce admin access in the admin portal.** The portal's route guard only checks that you are logged in, not that `IsAdmin` is true. Several write endpoints also only require a logged-in user rather than an admin.
4. **Restrict CORS** to your real frontend origins and use HTTPS in production.
5. **Remove the demo credentials** (`admin@frolic.com` / `admin123`) from `test-login.js` or change them.

## Production build

```bash
cd frontend      && npm run build   # outputs to frontend/dist
cd admin-portal  && npm run build   # outputs to admin-portal/dist
```

Serve the `dist` folders from any static host and run the backend with `npm start` behind a process manager such as PM2.

## License

MIT
