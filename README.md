# Skill Hub — Frontend Web Application

[![CI/CD Frontend](https://github.com/Chamiya09/Skill-Hub-FrontEnd/actions/workflows/frontend-deploy.yml/badge.svg)](https://github.com/Chamiya09/Skill-Hub-FrontEnd/actions)
[![React](https://img.shields.io/badge/React-19.x-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.x%2F8.x-646CFF.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC.svg)](https://tailwindcss.com/)
[![Monaco Editor](https://img.shields.io/badge/Monaco%20Editor-VS%20Code-1E1E1E.svg)](https://microsoft.github.io/monaco-editor/)
[![Azure App Service](https://img.shields.io/badge/Azure-App%20Service-0078D4.svg)](https://app-skillhub-frontend.azurewebsites.net)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The modern, responsive Single-Page Application (SPA) for **Skill Hub** — an enterprise AI-driven Applicant Tracking System (ATS), talent marketplace, and technical assessment platform. Engineered with **React 19**, **TypeScript**, and **Vite**, this client portal provides distinct role-based experiences for Job Seekers (Candidates), Recruiters / Hiring Companies, and Super Administrators.

---

## 📑 Table of Contents

- [🌟 User Portals & Feature Overview](#-user-portals--feature-overview)
- [🏛️ Application Architecture & State Management](#️-application-architecture--state-management)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Repository Structure](#-repository-structure)
- [📋 Prerequisites](#-prerequisites)
- [🚀 Quickstart & Local Setup](#-quickstart--local-setup)
- [⚙️ Environment Configuration](#️-environment-configuration)
- [🧪 Available Scripts & Testing](#-available-scripts--testing)
- [🎯 Key Workflows & User Guides](#-key-workflows--user-guides)
- [☁️ CI/CD & Deployment (Azure App Service)](#️-cicd--deployment-azure-app-service)
- [📄 License](#-license)

---

## 🌟 User Portals & Feature Overview

### 1. 💼 Candidate (Job Seeker) Portal
- **Job Discovery & Search:** Search, filter, and bookmark active vacancies with instant salary, department, and location indicators.
- **Interactive Digital CV Builder:** Comprehensive resume editor managing employment history, educational background, skills, certifications, and GitHub/portfolio projects.
- **In-Browser Coding Assessment IDE:** Full-fledged programming test environment powered by **Monaco Editor** (the engine behind VS Code) with syntax highlighting, sample test case execution, and final test submission.
- **Anti-Cheat Proctoring Engine:** Background listeners tracking tab-switching, screen blur events, and unauthorized navigation during live assessments.
- **AI Interview Preparation Hub:** Personalized study dashboards featuring AI-generated technical interview questions, behavioral scenarios, and preparation checklists tailored to applied vacancies.
- **Live Application Tracking:** Status tracking across the hiring lifecycle (`Applied` $\rightarrow$ `Screened` $\rightarrow$ `Shortlisted` $\rightarrow$ `Selected`).

### 2. 🏢 Employer / Recruiter Portal
- **Job Requisition Management:** Rich-text vacancy composer utilizing **React Quill** with sanitized HTML output, salary ranges, deadlines, and skill tagging.
- **AI-Powered Hiring Pipeline:** Applicant review board featuring autonomous AI match percentages ($0\text{--}100\%$), strengths breakdown, and missing skill radar visualizer.
- **Human-in-the-Loop (HITL) Assessment Studio:** Review, calibrate, edit, and publish AI-synthesized coding challenges before assigning them to candidates.
- **Candidate Shortlisting & Interview Selector:** Transition top-scoring applicants directly into interview rounds.
- **Interactive Monthly Planner:** Drag-and-drop interview scheduling calendar integrated with Google Calendar Sri Lankan public holiday feeds and an AI clash-free slot generation assistant.

### 3. 🛡️ Super Administrator Console
- **User & Company Management:** Comprehensive directory of candidates and employer accounts with suspend/reactivate toggles.
- **System Metrics & Auditing:** Platform overview metrics and contact inquiry ticketing.

---

## 🏛️ Application Architecture & State Management

```
+─────────────────────────────────────────────────────────────+
|               Skill Hub React SPA Architecture              |
+─────────────────────────────────────────────────────────────+
                               |
                   [ Browser Client / Router ]
                               |
        +──────────────────────+──────────────────────+
        |                      |                      |
[ Public Routes ]      [ Candidate Routes ]   [ Company / Admin ]
  - Home / About         - Dashboard            - Dashboard
  - Find Jobs            - Profile / CV         - Job Management
  - Job Details          - Coding Exam IDE      - Pipeline & Scoring
  - Auth (Login/Reg)     - Study Hub            - Planner & Calendar
        |                      |                      |
        +──────────────────────+──────────────────────+
                               |
                               v
               +───────────────────────────────+
               |   Global AuthContext & State  |
               | (JWT Persistence & User Role) |
               +───────────────────────────────+
                               |
                               v
               +───────────────────────────────+
               |      Axios / Fetch Client     |
               | (Bearer Interceptor & Error)  |
               +───────────────────────────────+
                               |
               +───────────────┴───────────────+
               |                               |
               v                               v
    [ ASP.NET Core Web API ]         [ Google Calendar API ]
```

---

## 🛠️ Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Core Framework** | React 19 (`react`, `react-dom`) | Modern, high-performance UI library with concurrent features |
| **Language** | TypeScript 5.x | Static typing, interface contracts, and compile-time safety |
| **Build Tooling & Bundler** | Vite 6.x / 8.x | Lightning-fast development server with Hot Module Replacement |
| **Routing** | React Router DOM v6 | Declarative client-side routing and protected route guards |
| **Code Editor** | `@monaco-editor/react` | In-browser VS Code editor for candidate coding assessments |
| **Rich Text Editor** | `react-quill-new` & `dompurify`| Sanitized WYSIWYG job description creation and rendering |
| **UI Icons** | `lucide-react` | Clean, modern feather icon set |
| **Testing Suite** | Vitest, React Testing Library, MSW | Unit, component, and Mock Service Worker integration testing |
| **Deployment** | Azure App Service (Linux) | Production cloud web hosting running on Node 20 LTS |

---

## 📂 Repository Structure

```
Skill-Hub-FrontEnd/
├── .github/
│   └── workflows/
│       ├── frontend-deploy.yml     # Automated Azure App Service CI/CD deployment
│       └── react-ci.yml            # CI validation workflow (lint, test, build)
├── public/                         # Static assets, logos, and favicon
├── src/
│   ├── components/                 # Reusable UI component modules
│   │   ├── dashboard/              # Metrics cards, statistics widgets
│   │   ├── interview-prep/         # Study guide cards, checklists & tips
│   │   ├── jobs/                   # Job vacancy cards, search filters
│   │   ├── layout/                 # Navigation bars, footers, sidebar scaffolds
│   │   ├── pipeline/               # Candidate pipeline review & AI match cards
│   │   ├── AiInterviewSchedulerModal.tsx # AI meeting scheduling modal
│   │   └── AiInterviewSchedulerModal.css
│   ├── context/                    # Authentication and session context providers
│   │   ├── AuthContext.tsx         # Context contracts and hooks
│   │   └── AuthProvider.tsx        # JWT token storage and state management
│   ├── pages/                      # Application route views
│   │   ├── admin/                  # Super Admin console views
│   │   ├── CandidateApplications.tsx # Candidate application status history
│   │   ├── CandidateAssessments.tsx  # Pending & completed exam list
│   │   ├── CandidateDashboard.tsx    # Candidate home dashboard
│   │   ├── CandidateExam.tsx         # Monaco IDE live coding exam environment
│   │   ├── CandidateInterviewPrep.tsx# AI interview preparation view
│   │   ├── CandidateProfile.tsx      # Comprehensive digital CV builder
│   │   ├── CandidateSavedJobs.tsx    # Bookmarked job vacancies
│   │   ├── CandidateStudyDashboard.tsx # Study resource center
│   │   ├── CreateJob.tsx / EditJob.tsx # Job posting authoring (React Quill)
│   │   ├── Dashboard.tsx             # Employer analytics dashboard
│   │   ├── FindJobs.tsx              # Public vacancy explorer
│   │   ├── HiringPipeline.tsx        # Applicant screening & AI match scoring
│   │   ├── JobDetailsPublic.tsx      # Public job description & application form
│   │   ├── MonthlyPlanner.tsx        # Interactive calendar with public holidays
│   │   ├── TechnicalAssessments.tsx  # HITL assessment question studio
│   │   └── UserManagement.tsx        # Admin user administration
│   ├── services/                   # HTTP service clients
│   │   ├── api.ts                  # Axios/fetch wrapper with JWT injection
│   │   └── googleCalendarService.ts# Google Calendar holiday API integration
│   ├── test/                       # Vitest and RTL test suites
│   │   ├── components/             # Component unit tests
│   │   ├── context/                # Authentication provider tests
│   │   ├── pages/                  # Page-level integration tests
│   │   ├── services/               # API service mock tests
│   │   └── setup.ts                # Test runner configuration & DOM setup
│   ├── App.tsx                     # Main route configuration and layout routes
│   ├── index.css                   # Global styling and Tailwind utilities
│   └── main.tsx                    # React application entry point
├── eslint.config.js                # ESLint v9 configuration
├── index.html                      # HTML5 template entry point
├── package.json                    # Dependencies, scripts, and package metadata
├── tsconfig.json                   # TypeScript compiler configuration
├── vite.config.ts                  # Vite build, plugins, and proxy configuration
└── vitest.config.ts                # Vitest test framework configuration
```

---

## 📋 Prerequisites

Before running the frontend locally, ensure you have:

- **Node.js:** `v20.x LTS` or higher ([Download Node.js](https://nodejs.org/))
- **npm:** `v10.x` or higher (bundled with Node.js)
- **Git**

Verify your versions:
```bash
node -v
npm -v
```

---

## 🚀 Quickstart & Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Chamiya09/Skill-Hub-FrontEnd.git
cd Skill-Hub-FrontEnd
```

### 2. Configure Environment Variables
Copy the template file to `.env`:
```bash
cp .env.example .env
```
Open `.env` and set the target backend API URL:
```env
# Backend API Base URL
VITE_API_BASE_URL=http://localhost:5155/api

# Google Calendar API Key (for national holiday synchronization)
VITE_GOOGLE_CALENDAR_API_KEY=YOUR_GOOGLE_CALENDAR_API_KEY
```

### 3. Install Node Dependencies
```bash
npm install
```

### 4. Run Development Server
```bash
npm run dev
```
Open your browser and navigate to:
**`http://localhost:5173`**

The development server features Hot Module Replacement (HMR) for instant source code reflection.

---

## ⚙️ Environment Configuration

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `VITE_API_BASE_URL` | **Yes** | `http://localhost:5155/api` | Base address of the Skill Hub ASP.NET Core REST API. |
| `VITE_GOOGLE_CALENDAR_API_KEY` | No | — | Google Cloud API key for querying public holiday feeds. |

---

## 🧪 Available Scripts & Testing

| Command | Action |
| :--- | :--- |
| `npm run dev` | Launches Vite local development server on port `5173`. |
| `npm run build` | Compiles TypeScript (`tsc -b`) and generates production bundle in `./dist`. |
| `npm run preview` | Spins up a local preview server for the compiled production build. |
| `npm run lint` | Runs ESLint across all `.ts` and `.tsx` source files. |
| `npm run test` | Executes the Vitest test runner once. |
| `npm run test:watch` | Runs Vitest in interactive watch mode for active TDD development. |
| `npm run test:coverage`| Executes tests with code coverage analysis output via V8. |

---

## 🎯 Key Workflows & User Guides

### Taking a Coding Assessment (Candidate)
1. Navigate to **My Assessments** from the candidate dashboard.
2. Select an active test and click **Start Exam**.
3. Read the problem description, memory constraints, and runtime limits.
4. Write your solution in the **Monaco IDE** editor.
5. Click **Run Tests** to validate against public test cases.
6. Click **Submit Final Assessment** to initiate automated proctored evaluation.
*(Note: Fullscreen changes and tab switching trigger proctoring security flags).*

### Managing the Hiring Pipeline (Recruiter)
1. Go to **Hiring Pipeline** and pick a job requisition.
2. View applicant cards with their calculated **AI Match Score**.
3. Click a candidate to open the **AI Semantic Gap Analysis** showing exact strengths and missing skills.
4. Advance candidates by clicking **Shortlist** or **Schedule Interview**.

### Scheduling Interviews with AI (Recruiter)
1. Navigate to **Monthly Planner**.
2. Click **AI Slot Generator**.
3. Select the job vacancy, candidate, and target date window.
4. The system automatically inspects Sri Lankan public holidays and interviewer commitments to suggest non-conflicting time slots.

---

## ☁️ CI/CD & Deployment (Azure App Service)

The web client is automatically built and deployed via **GitHub Actions** upon merging into `main`.

- **Live Production URL:** [https://app-skillhub-frontend.azurewebsites.net](https://app-skillhub-frontend.azurewebsites.net)
- **Workflow Configuration:** `.github/workflows/frontend-deploy.yml`

### Deployment Pipeline Stages:
1. **Build Job:**
   - Installs dependencies using `npm ci`.
   - Executes TypeScript type-checks and runs `npm run build`.
   - Injects production environment variables.
   - Archives `./dist` into a clean deployment package.
2. **Deploy Job:**
   - Deploys the package to Azure App Service (Linux Web App) via `azure/webapps-deploy@v3`.
   - Runs under PM2 serving static SPA files with `serve -s dist -l 8080`.
   - Routes all deep links (e.g. `/candidate/assessments`) back to `index.html` to eliminate 404 errors during browser refreshes.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
