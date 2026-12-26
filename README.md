# CampusSync 🚀

CampusSync is an all-in-one web platform designed to streamline student productivity, team collaboration, and career preparation through integrated artificial intelligence tools.

---

## ✨ Key Features
* **AI Document Summarizer:** Instantly condenses dense study notes and PDFs into core concepts.
* **Resume ATS Checker:** Analyzes resumes against industry standards to provide actionable improvement tips and ATS scores.
* **Teammate & Study Finder:** Connects students for project collaboration and group learning.

---

## 🛠️ Tech Stack
* **Frontend:** React, TanStack Start, Vite, Tailwind CSS, TypeScript
* **Backend:** Node.js, Express.js
* **AI Integration:** Google Gemini & Anthropic Claude APIs

---

## 📂 Project Structure

```text
├── backend/                # Express API server & AI routing
│   ├── .env.example        # Backend environment variables template
│   ├── package.json        # Backend dependencies & scripts
│   ├── package-lock.json   # Locked backend dependency versions
│   └── server.js           # Node.js / Express backend server
├── frontend/               # React + TanStack Start + Vite frontend
│   ├── public/             # Static assets
│   ├── scripts/            # Build scripts (build-dist.js)
│   ├── src/                # Application source code
│   │   ├── components/     # UI components
│   │   ├── hooks/          # Custom React hooks
│   │   ├── lib/            # Utility libraries & helpers
│   │   ├── routes/         # File-based routes
│   │   ├── routeTree.gen.ts# Generated router tree layout
│   │   ├── router.tsx      # Main router configuration
│   │   ├── server.ts       # SSR server entry
│   │   ├── start.ts        # Application start entry
│   │   └── styles.css      # Global CSS styles
│   ├── .env.example        # Frontend environment variables template
│   ├── package.json        # Frontend dependencies & scripts
│   ├── package-lock.json   # Locked frontend dependency versions
│   ├── tsconfig.json       # TypeScript configuration
│   └── vite.config.ts      # Vite build configuration
├── .gitignore              # Files ignored by Git
├── package.json            # Root convenience scripts
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

1. **Install dependencies:**
   ```bash
   npm run install:all
   ```
2. **Configure environment variables:**
   - Copy `backend/.env.example` to `backend/.env` and set `GEMINI_API_KEY` (and optionally `ANTHROPIC_API_KEY`).
   - Copy `frontend/.env.example` to `frontend/.env` and set `VITE_API_BASE_URL` if deploying frontend and backend separately.
3. **Run locally:**
   ```bash
   npm run dev:backend   # Starts Express API on http://localhost:10000
   npm run dev:frontend  # Starts Vite dev server
   ```
4. **Production build:**
   ```bash
   npm run build         # Builds frontend into frontend/.output and frontend/dist
   npm start             # Starts backend/server.js (serves frontend build if present)
   ```

---

## 👤 Author

**Ashutosh Gupta**
B.Tech Computer Science Engineering, GL Bajaj Group of Institutions, Mathura

- Connect with me on LinkedIn: https://www.linkedin.com/in/ashutosh-gupta-910148381

---
