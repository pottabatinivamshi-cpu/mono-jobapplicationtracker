# MONO — Job Application Tracker

<p align="center">
  <img src="docs/assets/mono-hero-minimal.svg" alt="MONO — Your career, organized. Track applications, manage resume versions, and prepare for interviews." width="100%">
</p>

<p align="center">
  <a href="https://mono-jobapplicationtracker.vercel.app"><img src="docs/assets/mono-link-website.svg" alt="Website: mono-jobapplicationtracker.vercel.app"></a>
  <a href="#deployment--security"><img src="docs/assets/mono-link-hosting.svg" alt="Hosting: Vercel"></a>
  <a href="#quick-start"><img src="docs/assets/mono-link-setup.svg" alt="Setup: Quick start"></a>
</p>

<p align="center">
  <a href="#purpose"><strong>Purpose</strong></a> &nbsp;·&nbsp;
  <a href="#example"><strong>Example</strong></a> &nbsp;·&nbsp;
  <a href="#features"><strong>Features</strong></a> &nbsp;·&nbsp;
  <a href="#architecture"><strong>Architecture</strong></a> &nbsp;·&nbsp;
  <a href="#quick-start"><strong>Quick start</strong></a>
</p>

**A full-stack MERN workspace for students and job seekers to organize applications, manage resume versions, and stay on top of interviews and follow-ups.**

## Purpose

Applying to multiple companies often means juggling spreadsheets, emails, job descriptions, and different versions of the same resume. It is easy to forget which resume was submitted, miss a follow-up, or lose track of an interview.

MONO replaces that fragmented process with one focused workspace. Every application, resume version, and interview is connected, so job seekers can see their progress and know what needs attention next.

## Example

A student applying for a data analyst internship uploads a tailored PDF labelled **Data Analyst — v2**, records an application for a fictional company, and links that resume to it.

When the company schedules an interview, the student adds its date and preparation notes. MONO moves the early-stage application to Interview, surfaces the upcoming interview on the dashboard, and keeps the original application and resume connected.

The illustration above represents this workflow; it is not a live screenshot or real applicant data.

## Features

| Workspace | What you can do |
| :--- | :--- |
| **Dashboard** | View application totals, status breakdown, recent activity, upcoming interviews and follow-ups due within seven days. |
| **Applications** | Track companies, roles, descriptions, recruiters, notes, job links and statuses; search, filter, sort and export to CSV. |
| **Resume manager** | Upload versioned PDFs, link a specific resume to applications, see usage counts, preview and download files. |
| **Interviews** | Schedule interviews, store meeting details and preparation notes, record results and review upcoming or completed interviews. |
| **Follow-ups** | Set follow-up dates and see overdue or upcoming actions on the dashboard. |
| **Account & access** | Register, sign in, manage profile details and access user-scoped records. |

### Application lifecycle

`Wishlist` → `Applied` → `Under Review` → `Interview` → `Offer`

Applications can also be marked Rejected or Withdrawn. Status changes are editable; the sequence illustrates a common progression, not a required one.

## Architecture

<img src="docs/assets/mono-architecture.svg" alt="React frontend sends JSON and multipart requests to Express. Authentication and validation precede controllers. Mongoose stores user-scoped records in MongoDB, and the resume storage service uses local disk or GridFS." width="100%">

- **Frontend:** React pages, validated forms, Axios requests and a responsive monochrome design system.
- **Backend:** Express REST API, cookie-based JWT authentication, server-side Zod validation and resource controllers.
- **Data:** Mongoose models for users, applications, resumes and interviews. Every application-related record is scoped to the authenticated user.
- **PDF storage:** Local files in development, or persistent MongoDB GridFS on hosted deployments. Vercel uses GridFS automatically.

An application optionally links to one resume; a resume can be used by many applications. Each interview belongs to an application. Deleting a resume unlinks its applications, and deleting an application removes its interviews.

## Tech stack

<img src="docs/assets/mono-stack.svg" alt="React and Vite for the UI, Express and Node.js for the API, MongoDB and Mongoose for data, Zod and React Hook Form for validation, JWT and bcrypt for authentication, GridFS and Multer for PDF storage." width="100%">

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 19, Vite, React Router, Axios, Bootstrap 5, Lucide, custom CSS |
| Backend | Node.js, Express 5, Mongoose |
| Database | MongoDB, GridFS |
| Forms & validation | React Hook Form, Zod |
| Authentication | bcryptjs, jsonwebtoken, HTTP-only cookies |
| Uploads | Multer, PDF signature checking, local disk or GridFS |

## Quick start

**Prerequisites:** Node.js 22.12+ (Node 24 recommended), npm, Git, and a local MongoDB instance or a MongoDB Atlas database.

```bash
git clone https://github.com/pottabatinivamshi-cpu/mono-jobapplicationtracker.git
cd mono-jobapplicationtracker
npm run install:all
cp server/.env.example server/.env
```

On Windows PowerShell, replace the last command with `Copy-Item server/.env.example server/.env`.

Configure `server/.env` using your own database connection and a private session secret:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/mono
PORT=5000
CLIENT_URL=http://localhost:5173
NODE_ENV=development
SESSION_SECRET=<your-generated-secret>
STORAGE_DRIVER=local
COOKIE_SAMESITE=lax
```

Generate a random secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Copy the generated secret into `SESSION_SECRET`, then start the app:

```bash
npm run dev
```

Open **http://localhost:5173**, register an account, and add your first application. The API health endpoint is **http://localhost:5000/api/health**. Vite proxies requests to the backend during development.

To load synthetic sample data in a **separate local test database only**, use `npm run seed`. The seed script creates or resets a known demo account; never use it against production.

To check the production build:

```bash
npm run build
```

### Project structure

```text
mono-jobapplicationtracker/
├── client/            React pages, components, forms and API client
├── server/            Express routes, controllers, models and storage
├── api/index.js        Vercel serverless entry
├── docs/              Visual assets and technical reference
├── vercel.json         Vercel build and routing configuration
├── render.yaml         Render deployment blueprint
└── package.json        Shared development and build commands
```

## Deployment & security

The repository includes configurations for Vercel (same-origin frontend and serverless API) and Render (Express serving the built frontend). See the **[technical reference](docs/technical-reference.md)** for full installation, environment variables, data model, API endpoints, deployment steps, and previously documented testing.

Passwords are bcrypt-hashed, JWTs are stored in HTTP-only cookies, and record ownership is checked server-side. PDF uploads are checked for type, signature and size. Keep environment files, database credentials and real resumes out of Git. Use GridFS for deployments with nonpersistent filesystems. These mechanisms are not a substitute for a full security audit.

## Limitations

- Resume PDFs are limited to 4 MB; metadata and job descriptions are entered manually.
- Follow-up reminders are displayed inside the app only; no email, push notifications or calendar synchronization.
- Password reset and email verification are not implemented.
- Local file storage is unsuitable for ephemeral hosting environments.
- Accounts are single-user workspaces without sharing or collaboration.

## Future improvements

- **Resume parsing:** extract relevant skills and metadata from uploaded PDFs, with user review before saving.
- **Job description assistance:** accept pasted text or supported job-posting links and synthesize key requirements for review.
- **Smart reminders:** optional email notifications and calendar exports for interviews and follow-ups.
- **Pipeline analytics:** track response rate, time in each stage and outcomes by resume version.
- **Kanban view:** drag-and-drop application statuses with the existing table as an alternative.
- **Account recovery and deletion:** add password reset, email verification and user-controlled account cleanup.

---

<p align="center"><strong>MONO</strong> · Your career, organized.</p>
