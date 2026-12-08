# SOUL (SoulSync) — Mental Health Platform

> A full-stack Progressive Web Application (PWA) built to break mental health stigma on university campuses through **SHA-256 identity anonymization**, **validated clinical screenings**, **24/7 AI support**, and **confidential counselor triage**.


---

## Problem Statement & Solution

**The Problem:** College students frequently avoid campus counseling due to **stigma, fear of identity exposure**, and lack of early risk detection or 24/7 accessible support.

**The Solution:** **SOUL** decouples clinical care from student identity. Students complete validated self-assessments, track daily wellness, chat with AI assistants, and book counseling sessions—while counselors and institutional admins interact **only with SHA-256 anonymized IDs and ticket numbers**, never seeing personal student identities.

---

## Core Features

### Student Experience
- **Validated Clinical Screenings:** Built-in **PHQ-9** (depression), **GAD-7** (anxiety), **GHQ-12** (general health), and **PSS** (perceived stress) assessments with automatic risk-level classification (`low`, `moderate`, `high`, `critical`).
- **24/7 AI Support:**
  - **AI Chat Assistant:** Powered by Google Gemini (`@google/generative-ai`), contextualized with the student's latest stress score and profile.
  - **Virtual Talking Psychiatrist (CopeMate):** Interactive AI video avatar powered by the **Tavus** API.
- **Confidential Appointment Booking:** Browse counselor availability by date and specialization, book online or in-person slots, and track sessions via unique ticket IDs (`BK-YYMMDD-HHMM-XXXX`).
- **Real-Time Video & Whiteboard:** Peer-to-peer WebRTC counseling rooms via **ZegoCloud** and interactive whiteboard sessions (`zego-superboard-web`).
- **Daily Wellness & Resource Hub:** Track sleep, water intake, meditation, physical activity, daily wellness tasks, relaxing music (**SoulStation**), and nearby psychiatrists on an interactive **Leaflet** map.

### Admin & Counselor Dashboard (RBAC)
- **Zero-PII Triage:** Moderate and critical screenings auto-generate flagged cases identified strictly by deterministic **SHA-256 hashed IDs** (`STU-YYYY-XXXXXXXX`).
- **Role-Based Access Control:** Separate permissions for `super_admin`, `counsellor`, and `dept_admin` secured with `bcrypt` and `JWT`.
- **Appointment Workflow:** Counselors can confirm, reject (with reason), complete sessions, log confidential notes, and schedule follow-ups.
- **Institutional Analytics:** MongoDB aggregation pipelines powering risk distribution, common issue trends, department breakdowns, and monthly reports via **Recharts**.

---

## Privacy & Anonymization Architecture

SOUL enforces privacy at three layers of the backend:

1. **Cryptographic Hashing (`backend/controllers/userController.js`):**
   Deterministically converts a student's ID into an irreversible identifier (`STU-<YEAR>-<8_CHAR_SHA256_HEX>`) when creating flagged cases.
2. **Database Projection (`backend/routes/adminRoutes.js`, `bookingRoutes.js`):**
   Admin and counselor queries explicitly exclude PII fields (e.g., `.select('-studentId')`, `.select('-studentInfo.clerkId -studentInfo.email -studentInfo.firstName -studentInfo.lastName')`).
3. **Response Payload Masking (`backend/routes/bookingRoutes.js`):**
   Counselor and admin booking views overwrite student metadata with synthetic placeholders (`Anonymous Student` / `anonymous@student.system`) while preserving appointment context and `ticketId`.

```text
Student (Clerk Auth)
   │
   ├──► Assessment Submission (/api/submit-screening)
   │       └──► Clinical Risk Engine ──► Moderate/Critical? ──► SHA-256 Hash (STU-YYYY-XXXX)
   │                                                                   │
   ├──► Confidential Booking (/api/bookings/create)                    ▼
   │       └──► Ticket ID (BK-...) + PII Stripped ──────────► FlaggedCases & Bookings (MongoDB)
   │                                                                   │
   └──► WebRTC Video Session (ZegoCloud) ◄────────────────────► Counselor / Admin Dashboard (JWT RBAC)
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, React Router v6, Recharts, Lucide React, Leaflet |
| **Backend** | Node.js, Express.js, Mongoose ODM |
| **Database** | MongoDB |
| **Authentication** | Clerk (Student Auth), Firebase Admin SDK (Custom Token Verification), JWT + bcrypt (Admin/Counselor RBAC) |
| **AI & Real-Time** | Google Gemini (`@google/generative-ai`), Tavus API, ZegoCloud WebRTC (`@zegocloud/zego-uikit-prebuilt`, `zego-superboard-web`) |

---

## Project Structure

```text
Synced-main/
├── backend/
│   ├── config/             # Gemini & Firebase configuration
│   ├── controllers/        # Screening, risk scoring, task & chat controllers
│   ├── middleware/         # Student token verification (Firebase / fallback)
│   ├── models/             # Mongoose schemas (User, Admin, Booking, FlaggedCase, CounsellorProfile, Resource, Feedback)
│   ├── routes/             # REST API routes (user, admin, booking, chat, tavus)
│   ├── index.js            # Express entrypoint & MongoDB connection
│   └── seed*.js            # Database seeding utilities for admins & counselor profiles
├── src/
│   ├── admin/              # RBAC Admin & Counselor dashboard pages/components
│   ├── components/         # Assessments (PHQ-9, GAD-7, GHQ-12, PSS), Booking, ChatBot, Tavus, SoulStation, Map, Whiteboard
│   ├── config/             # Firebase client & API config
│   ├── contexts/           # Theme / accessibility context
│   ├── pages/              # Home, Sign-in/Sign-up, Profile, GoLive video page
│   └── App.tsx             # Client routing & protected admin routes
├── ADMIN_SETUP_README.md   # Detailed admin setup & credentials guide
└── package.json            # Frontend dependencies & scripts
```

---

## REST API Overview

### Student & Wellness (`/`)
- `POST /user/create` — Create or update student profile
- `GET /user/:email` — Fetch student profile and assessment history
- `POST /user/:email/daily-update` — Log daily sleep, water, meditation, and physical activity
- `POST /user/:email/pss` — Record Perceived Stress Scale score
- `POST|GET|PUT|DELETE /user/:email/tasks` — Full CRUD for daily wellness tasks
- `POST /api/submit-screening` — Process PHQ-9 / GAD-7 / GHQ-12 / comprehensive screenings & auto-flag high-risk cases

### Confidential Bookings (`/api`)
- `GET /api/bookings/counsellors` — List active counselors filtered by date & specialization *(Student Auth)*
- `POST /api/bookings/create` — Create an anonymized appointment & generate `ticketId` *(Student Auth)*
- `GET /api/bookings/my-bookings` — Fetch student's own bookings *(Student Auth)*
- `PATCH /api/bookings/:bookingId/cancel` — Cancel a pending/confirmed booking *(Student Auth)*
- `GET /api/admin/counsellor/pending-bookings` — View anonymized pending requests *(Counselor RBAC)*
- `PATCH /api/admin/counsellor/booking/:bookingId/confirm|reject|complete` — Manage session lifecycle *(Counselor RBAC)*

### Admin & Analytics (`/api`)
- `POST /api/admin/login` — Authenticate staff & issue 8h JWT
- `GET /api/admin/dashboard/overview` — Aggregated counts, recent anonymized cases & top issues
- `GET /api/admin/flagged-cases` — Paginated, filterable flagged cases (PII stripped)
- `PATCH /api/admin/flagged-cases/:caseId/assign` — Assign counselor & set follow-up
- `GET /api/admin/analytics` — MongoDB aggregation trends (`7d`, `30d`, `90d`)

### AI Integrations (`/`)
- `POST /chat` — Context-aware Gemini mental health assistant
- `POST /tavus/conversations` — Start interactive Tavus AI video conversation

---

## Local Setup & Installation

### Prerequisites
- **Node.js** (v16+)
- **MongoDB** (Local or MongoDB Atlas URI)
- Accounts/keys for Clerk, Firebase Admin, ZegoCloud, Google Gemini, Tavus, and RapidAPI (optional)

### 1. Clone the Repository
```bash
git clone https://github.com/Aditijainnn/Synced.git
cd Synced
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create a `backend/.env` file:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
```

Place your Firebase Admin service account key at `backend/config/firebase-service-account.json`.

*(Optional)* Seed sample admin/counselor accounts (see [ADMIN_SETUP_README.md](./ADMIN_SETUP_README.md)):
```bash
node seedAdminData.js
npm run seed-admins
npm run create-profiles
```

Start the backend server (runs on `http://localhost:3000`):
```bash
npm start
```

### 3. Frontend Setup
Open a new terminal in the project root:
```bash
npm install
```

Create a `.env` file in the root directory:
```env
VITE_ZEGOCLOUD_APPID=your_zegocloud_app_id
VITE_ZEGOCLOUD_SERVER_SECRET=your_32_char_zegocloud_server_secret
VITE_ZEGO_APP_ID=your_zego_app_id
VITE_ZEGO_SERVER_URL=your_zego_server_url
VITE_RAPIDAPI_KEY=your_rapidapi_key
```

Start the Vite dev server (runs on `http://localhost:5173`):
```bash
npm run dev
```

---

## Production Deployment Notes

When deploying the frontend (e.g., **Vercel**) and backend (e.g., **Render / Railway**):
- Move any development keys currently stored in config/route files (Gemini, Tavus, Clerk, RapidAPI) into environment variables and rotate exposed keys.
- Update the `cors({ origin: ... })` setting in `backend/index.js` to allow your deployed frontend domain (`https://sih-2025-ruby.vercel.app`).
- Replace `http://localhost:3000` API endpoints in the frontend with an environment variable (e.g., `VITE_API_URL`) pointing to your hosted backend.
- Add your production domain to allowed origins in the **Clerk** and **Firebase** dashboards.

---
