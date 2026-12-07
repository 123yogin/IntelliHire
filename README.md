# IntelliHire

A role-based online assessment and proctored examination web application built with React, TypeScript, Tailwind CSS, and Supabase.

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5.3-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.3.5-646CFF?logo=vite&logoColor=white)
![Tailwind%20CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4.1-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-2.50.0-3ECF8E?logo=supabase&logoColor=white)

## Features

- **Role-Based Dashboards & Routing**: Dedicated views and route guards for **Admin**, **Recruiter**, and **Student** personas (`src/App.tsx`, `src/components/Layout/Sidebar.tsx`), backed by a demo role-selector login persisted in `localStorage` (`src/context/AuthContext.tsx`).
- **Multi-Step Test Builder & Catalog**: Recruiters can author assessments through a three-step workflow covering test metadata, MCQ question creation (difficulty, topic, marks), and proctoring/scoring configuration (`src/components/Test/CreateTest.tsx`) and view a read-only list of tests and their questions (`src/components/Test/MyTests.tsx`). Admins can search, edit, toggle active status, and delete tests stored in Supabase (`src/components/Test/AllTests.tsx`, `src/components/Test/EditTestModal.tsx`).
- **Timed Exam Interface & Browser Monitoring**: Candidates take timed assessments (`src/components/Exam/ExamInterface.tsx`) featuring a countdown timer with auto-submit, question navigator, flag-for-review markers, MCQ and subjective answer inputs, live webcam/microphone stream via the browser MediaDevices API, real `visibilitychange` tab-switch tracking, and a simulated proctoring monitor for demonstration events.
- **Student & Candidate Management**: Admins can register students individually (`src/components/Students/AddStudentModal.tsx`), bulk import records from CSV, filter by course, search by name/email/enrollment number, and export `students.csv` (`src/components/Students/StudentManagement.tsx`). Recruiters get a read-only candidate directory (`src/components/Students/Candidates.tsx`).
- **Results, Analytics & Report Exports**: Automatic MCQ grading, detailed question-by-question answer review (`src/components/Exam/ExamResults.tsx`), searchable and sortable results cards (`src/components/Results/Results.tsx`), interactive Recharts charts for candidate growth and violation trends (`src/components/Analytics.tsx`), and downloadable `.txt` summary reports.
- **Database Seeding Utility**: Included `seed.js` CLI script (`npm run seed`) to populate Supabase tables with sample organizations, profiles, students, questions, tests, exam sessions, responses, results, and proctoring events.

## Tech Stack

- **Frontend**: React 18.3, TypeScript 5.5, React Router DOM 6.26
- **Styling & UI**: Tailwind CSS 3.4, PostCSS, Autoprefixer, Lucide React
- **Charts**: Recharts 2.15
- **Backend / Database**: Supabase (`@supabase/supabase-js` 2.50)
- **Build & Tooling**: Vite 6.3, ESLint 9, TypeScript ESLint, dotenv

## Architecture

```mermaid
flowchart LR
  User[Browser User] --> Router[React Router and AuthContext]
  Router --> Dashboards[Role Dashboards and Views]
  Router --> Exam[ExamInterface]
  Exam --> BrowserAPIs[MediaDevices and Visibility API]
  Dashboards --> AppCtx[AppContext State]
  Exam --> AppCtx
  AppCtx --> SupaClient[Supabase JS Client]
  SupaClient --> SupabaseDB[(Supabase PostgreSQL)]
  SeedScript[seed.js CLI] --> SupabaseDB
```

## Project Structure

```text
IntelliHire/
├── .bolt/                    # Bolt template configuration
├── .vscode/                  # Editor extension recommendations
├── src/
│   ├── components/
│   │   ├── Auth/             # LoginForm with role selection
│   │   ├── Dashboard/        # AdminDashboard, RecruiterDashboard, StudentDashboard
│   │   ├── Exam/             # ExamInterface and ExamResults
│   │   ├── Layout/           # Navbar and responsive Sidebar
│   │   ├── Results/          # Searchable exam results & TXT report export
│   │   ├── Students/         # StudentManagement, AddStudentModal, Candidates
│   │   ├── Test/             # CreateTest, AllTests, MyTests, AvailableTests, MyResults, EditTestModal
│   │   ├── Analytics.tsx     # Recharts analytics dashboard
│   │   └── Settings.tsx      # Account form and local notification/theme preferences
│   ├── context/
│   │   ├── AppContext.tsx    # Supabase data fetching & mutations
│   │   └── AuthContext.tsx   # Demo localStorage authentication state
│   ├── types/
│   │   └── index.ts          # TypeScript interfaces
│   ├── App.tsx               # Application shell & role-based routes
│   ├── main.tsx              # Entry point
│   └── supabaseClient.ts     # Supabase client initialization
├── index.html                # HTML entry template
├── package.json              # Dependencies and npm scripts
├── seed.js                   # Supabase sample data seeder
├── tailwind.config.js        # Tailwind CSS configuration
├── tsconfig.json             # TypeScript configuration
└── vite.config.ts            # Vite bundler configuration
```

## Run Locally

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the repository root with your Supabase project credentials:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
# Optional: used by seed.js to bypass Row Level Security when seeding
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key-here
```

Ensure your Supabase database contains the tables used by the application (`students`, `tests`, `results`) and, if using `seed.js`, `organizations`, `profiles`, `questions`, `exam_sessions`, `exam_responses`, and `proctoring_events`.

### 3. Seed sample data (optional)

```bash
npm run seed
```

### 4. Start the development server

```bash
npm run dev
```

### 5. Other available scripts

```bash
npm run build     # Build the production bundle into dist/
npm run preview   # Preview the production build locally
npm run lint      # Run ESLint across the repository
```
