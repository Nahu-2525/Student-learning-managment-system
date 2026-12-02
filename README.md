# LearnSpace — Student Learning Management System

A portfolio-ready MERN learning platform with a responsive learner experience and a role-aware instructor studio. The repository is a small npm-workspaces monorepo: a Vite/React client and an Express/Mongoose API.

## Features

- Public course discovery with text search, category filters, course previews, and a responsive course catalog.
- Student registration and sign-in; short-lived JWT access tokens with rotating, HTTP-only refresh cookies.
- Protected learner dashboard, enrollment, persisted lesson completion, quiz scoring and attempt history, and printable course certificates.
- Instructor/admin course authoring with modules, video/article/quiz lessons, draft publishing, and enrollment/completion counts.
- Zod request validation, password hashing, role-based authorization, rate limits, Helmet, credentialed CORS, and centralized API errors.
- Seeded instructor, student, admin, courses, curriculum, and quizzes for a quick local start.

## Requirements

- Node.js 20+ and npm 10+
- MongoDB 6+ (local or hosted)

## Setup

From the repository root in PowerShell:

```powershell
npm.cmd install
Copy-Item server\.env.example server\.env
Copy-Item client\.env.example client\.env
```

In PowerShell, use `npm.cmd` instead of `npm` if the execution policy blocks `npm.ps1`. This avoids changing your machine's PowerShell security policy.

### Connect MongoDB Atlas

1. In MongoDB Atlas, create a cluster, then create a **Database User** and grant it read/write access to the target database.
2. Under **Network Access**, allow the IP address of the computer or server running this API. Avoid `0.0.0.0/0` except for temporary development testing.
3. Choose **Connect → Drivers** and copy the Node.js connection string. Replace the username, password, and cluster host in `MONGODB_URI` in `server\.env`; set the database path to `lms_db`.
4. URL-encode any reserved characters in the database user's password (for example `@` as `%40`). Keep the connection string private.
5. Set `JWT_SECRET` to a cryptographically random secret of at least 24 characters. The API derives distinct access and refresh signing keys from this value. Alternatively, configure separate `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` values.

Atlas creates the `lms_db` database and its collections when the first records are written. After configuring the URI and starting the cluster, run the seed command below; it creates the collections, indexes, and sample content. Set `CLIENT_URL` to the exact browser origin. Set `VITE_API_URL` in `client\.env` if the API is not at `http://localhost:5000/api`.

Seed demo content and run both workspaces:

```powershell
npm.cmd run seed
npm.cmd run dev
```

To run only one workspace, use `npm.cmd run client` or `npm.cmd run server`.

Open [http://localhost:5173](http://localhost:5173). Seeded demo accounts:

| Role | Email | Password |
| --- | --- | --- |
| Student | `sofia@learnspace.dev` | `student123` |
| Student | `jordan@learnspace.dev` | `student123` |
| Student | `amara@learnspace.dev` | `student123` |
| Instructor | `alex@learnspace.dev` | `instructor123` |
| Instructor | `priya@learnspace.dev` | `instructor123` |
| Admin | `admin@learnspace.dev` | `admin12345` |

`npm.cmd run seed` is safe to rerun for the demo accounts and course slugs; it updates their sample profile/course content and resets Sofia's sample enrollments to demonstrate an in-progress course and an earned certificate. Do not use the published demo credentials in a public deployment. The API listens at `http://localhost:5000`; `GET /api/health` is its health check.

Production client assets can be built with `npm run build`; run the API with `npm start`. Deploy the client and API behind HTTPS, configure the exact allowed browser origin, and provide unique secrets and a production MongoDB URI through the deployment environment.

## Architecture

```text
client/src/
  app/          Router, providers, role-gated routes, auth context
  components/   Shared app shell, course cards, UI states
  lib/          API client and access-token refresh handling
  pages/        Catalog, auth, learner, course, certificate, instructor views
  styles/       Tailwind entry and responsive design system
server/src/
  config/       Environment validation and MongoDB connection
  controllers/  Auth, course, and learning business logic
  middleware/   Auth/roles, request validation, centralized errors
  models/       Mongoose schemas and indexes
  routes/       REST route composition
  validators/   Zod request schemas
  utils/        App errors and async route wrapper
```

Client queries use TanStack Query; authentication state is held in React context. The API returns JSON under `{ success, data }` and uses HTTP-only refresh cookies plus bearer access tokens. Passwords are bcrypt-hashed. Public registration always creates a student; instructor/admin roles are provisioned by an administrator or the seed script.

### Frontend routes

| Route | Page |
| --- | --- |
| `/` | Landing page, live platform metrics, featured courses, categories, and role-specific calls to action |
| `/courses` | Searchable catalog with category, level, and sort filters |
| `/courses/:slug` | Course overview, expandable syllabus, instructor details, enrollment |
| `/about` | Platform mission, learning approach, certificate information, and demo accounts |
| `/login`, `/register` | Dedicated sign-in and registration experiences |
| `/dashboard` | Protected student progress dashboard |
| `/learn/:slug` | Protected course player with per-lesson notes and progress |
| `/certificates/:id` | Protected printable certificate |
| `/instructor` | Protected instructor/admin studio and multi-step course builder |

## Data model

- **User** stores normalized email, password hash, display name, role, and avatar. Email and role are indexed.
- **Course** stores instructor ownership, a unique URL slug, category/level/publication state, metadata, and ordered nested modules/lessons/resources/quizzes. Indexes support slug lookup, published category browsing, and text search.
- **Enrollment** stores the student/course pair, per-lesson completion timestamps, aggregate percent, and completion time. A unique compound index prevents duplicate enrollments.
- **QuizAttempt** stores submitted answer indexes, score, pass result, and timestamp. Student/course/lesson lookup is indexed.
- **RefreshToken** stores a SHA-256 token hash (never the raw cookie token), expiry, and user reference. A TTL index expires old records.
- **Certificate** stores student/course, unique certificate number, and issue date; student/course is unique.

Lessons and their quizzes are embedded in a course so the player can fetch an ordered curriculum in one read. Enrollment, assessment, token, and certificate records are separate collections because they are learner-specific, independently queried data.

## API

The concise endpoint reference and request examples are in [`server/API.md`](server/API.md). Authenticated routes require `Authorization: Bearer <accessToken>`; the refresh cookie is HTTP-only and is rotated at `POST /api/auth/refresh`.
