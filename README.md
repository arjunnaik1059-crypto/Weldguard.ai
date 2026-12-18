<div align="center">

# 🛡️ WeldGuard AI

### Welder Eye & Fume Safety Companion

**Track exposure. Recognise warning signs. Make safer decisions.**

![Occupational Safety](https://img.shields.io/badge/FOCUS-OCCUPATIONAL%20SAFETY-F59E0B?style=for-the-badge)
![AI Assisted](https://img.shields.io/badge/AI-GEMINI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Full Stack](https://img.shields.io/badge/APP-FULL%20STACK-0D9488?style=for-the-badge)

![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white)
![REST API](https://img.shields.io/badge/REST-API-7C3AED?style=flat-square)
![JSON](https://img.shields.io/badge/Storage-JSON-D97706?style=flat-square&logo=json&logoColor=white)

[🚀 Quick Start](#quick-start) · [🔑 API Key Setup](#gemini-setup) · [✨ Features](#features) · [🧩 Architecture](#architecture) · [🛠 Troubleshooting](#troubleshooting)

</div>

---

## 01 · The problem

Welders face repeated exposure to intense arc radiation, sparks and hazardous metal fumes. Eye symptoms can go unreported or untreated, while inadequate protection can increase occupational health risks.

WeldGuard AI brings shift-level exposure tracking, symptom guidance, protective equipment recommendations and follow-up records into a single full-stack web application.

| 🟠 Eye hazards | 🟣 Fume hazards | 🔵 Follow-up gaps |
| :--- | :--- | :--- |
| Arc-related photokeratitis (welder's flash) and spark-related eye injuries | Hexavalent chromium, zinc oxide fumes and manganese exposure | Unrecorded symptoms, delayed care and incomplete treatment records |

> [!IMPORTANT]
> WeldGuard AI is a safety-awareness and decision-support project, not a medical diagnostic tool or a certified occupational safety system. AI or rule-based results cannot establish that an exposure is safe. Seek qualified medical care for concerning symptoms and follow workplace safety procedures and applicable standards.

<a id="features"></a>

## 02 · What you can do

| Module | What it does | Open locally |
| :--- | :--- | :--- |
| 📊 **Safety Dashboard** | View untreated symptomatic cases, high/critical shifts, PPE compliance, arc-on minutes and urgent follow-up alerts. | [Dashboard](http://localhost:3000/) |
| 📝 **Shift Exposure Logs** | Create, view, filter, update and delete shift records with validated inputs. | [Logs](http://localhost:3000/logs) |
| 🧠 **AI Symptom Triage** | Review eye and fume symptoms, urgency categories, first-aid guidance, warnings and fume alerts. | [Triage](http://localhost:3000/triage) |
| 🥽 **AI PPE Advisor** | Get guidance on lens shade, respirator selection and ventilation based on welding conditions. Pre-fill a new shift log. | [PPE Guide](http://localhost:3000/ppe-guide) |

**Exposure records:** welding process, base metal, amperage, arc duration, lens shade, respirator, ventilation and post-shift symptoms.

**Treatment tracking:**

```mermaid
flowchart LR
    A[Untreated] --> B[First Aid Applied]
    B --> C[Clinic Scheduled]
    C --> D[Treated / Cleared]
    classDef orange fill:#F59E0B,stroke:#92400E,color:#111827;
    classDef blue fill:#38BDF8,stroke:#0369A1,color:#111827;
    classDef purple fill:#C4B5FD,stroke:#6D28D9,color:#111827;
    classDef green fill:#34D399,stroke:#047857,color:#111827;
    class A orange;
    class B blue;
    class C purple;
    class D green;
```

The statuses represent follow-up recordkeeping, not a medically prescribed treatment sequence.

### AI triage categories

| Category | Meaning |
| :--- | :--- |
| 🟢 Low / Monitor | Lower urgency according to the tool; not proof that an injury is absent. |
| 🟠 Urgent (Clinic <24h) | Prompt professional evaluation is indicated by the tool. |
| 🔴 Emergency (Immediate ER) | Seek emergency medical attention immediately. |

Do not wait for an AI result when emergency care is needed.

<a id="quick-start"></a>

## 03 · Quick start

You can run the project locally on macOS, Windows or Linux. **You do not need the repository owner's Gemini API key.** Each user can configure their own key, or initially use the documented rule-based fallback.

### Step 1 — Install the required software

| Requirement | Where to get it |
| :--- | :--- |
| Node.js (a supported LTS release recommended) | [Download Node.js](https://nodejs.org/en/download) |
| npm (included with Node.js) | Comes with Node.js |
| Git (optional if downloading ZIP) | [Download Git](https://git-scm.com/downloads) |
| VS Code or another editor | [Download VS Code](https://code.visualstudio.com/download) |

Check Node.js and npm in your terminal:

```bash
node -v
npm -v
```

Next.js 15 requires at least Node.js 18.18. Use a currently supported LTS version rather than an end-of-life release, and follow any version specified by the repository's `package.json`.

### Step 2 — Download the project

**Option A — Download ZIP (easiest for beginners)**

1. Open this repository on GitHub.
2. Click the green **Code** button, then **Download ZIP**.
3. Extract the ZIP file.
4. Open the extracted project folder in VS Code using **File → Open Folder**.
5. Select **Terminal → New Terminal**. Make sure the terminal is in the folder containing `package.json`.

**Option B — Clone using Git**

Copy the HTTPS URL from GitHub's **Code** menu. Replace the example placeholders below with the actual repository URL and folder name before running:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### Step 3 — Install dependencies

```bash
npm install
```

This installs the packages required by the application. Do not run the command from a different folder.

<a id="gemini-setup"></a>

### Step 4 — Configure your own Gemini API key (optional)

![Private Key](https://img.shields.io/badge/KEY-KEEP%20PRIVATE-DC2626?style=for-the-badge&logo=googlegemini&logoColor=white)

The Gemini-powered features need an API key. The existing project documentation describes an OSHA/ANSI rule-based fallback when `GEMINI_API_KEY` is not configured, so you can also start without one. Fallback guidance is not a certification of compliance.

**A. Obtain a key from Google AI Studio**

[![Open Google AI Studio](https://img.shields.io/badge/GET%20YOUR%20GEMINI%20API%20KEY-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/apikey)

1. Open [Google AI Studio — API Keys](https://aistudio.google.com/apikey).
2. Sign in with your Google account and accept any required terms.
3. Copy your existing key or choose **Create API key** if you need a new one. Select or create a project if prompted.
4. Keep the copied key private. Do not paste it into GitHub, chat messages, issues or screenshots.

The API may have usage limits, eligibility requirements or charges depending on your Google project. Check [billing](https://ai.google.dev/gemini-api/docs/billing) and your usage before enabling paid access.

**B. Create your local environment file**

Copy `.env.example` to a new file named `.env.local` in the project root (next to `package.json`). You can do this using your editor or the appropriate terminal command:

macOS / Linux / Git Bash:

```bash
cp .env.example .env.local
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

If the example file is missing, create `.env.local` manually. If you already have a `.env.local` file, edit it rather than overwriting your existing settings.

Open `.env.local` and enter the following configuration:

```dotenv
GEMINI_API_KEY=PASTE_YOUR_OWN_API_KEY_HERE
GEMINI_MODEL=gemini-2.5-flash
```

Replace `PASTE_YOUR_OWN_API_KEY_HERE` with your own key, without extra spaces. Keep the model setting from the project configuration; if Google no longer offers it to your account, consult the [model documentation](https://ai.google.dev/gemini-api/docs/models) and select a supported compatible model.

To start in fallback mode, leave the key empty (`GEMINI_API_KEY=`) or omit the key variable. Do not leave a fake placeholder as the key.

**C. Make sure the key cannot be accidentally committed**

Ensure `.gitignore` includes these patterns (add them if missing):

```gitignore
.env
.env.*
!.env.example
```

If Git is available, run this read-only check before committing:

```bash
git check-ignore -v .env.local
```

You should see a matching ignore rule. Also check that `git ls-files -- .env.local` prints nothing; already tracked files are not protected by `.gitignore` alone.

> [!CAUTION]
> Never commit a real API key, include it in React components, or rename it to `NEXT_PUBLIC_GEMINI_API_KEY`. Keep the key server-side. If a key was previously committed or exposed, revoke or rotate it in Google AI Studio immediately. Deleting it from a later commit does not remove it from Git history.

### Step 5 — Start the website

```bash
npm run dev
```

Open the address printed in the terminal. The default is:

[![Open WeldGuard AI Locally](https://img.shields.io/badge/OPEN%20WELDGUARD%20AI-localhost%3A3000-16A34A?style=for-the-badge&logo=googlechrome&logoColor=white)](http://localhost:3000)

Keep the terminal running while using the website. To stop the development server, press `Ctrl + C` in the terminal. Restart it after changing `.env.local`.

### Ready-to-use checklist

- [ ] Download or clone this repository.
- [ ] Install Node.js and run `npm install`.
- [ ] Configure your own Gemini key locally, or leave it unset for fallback mode.
- [ ] Check that `.env.local` is ignored by Git.
- [ ] Run `npm run dev` and open the local website.
- [ ] Try the dashboard, logs, triage and PPE guide using fictional sample data.

<a id="architecture"></a>

## 04 · How it works

```mermaid
flowchart TD
    U[User / Browser] --> UI[Next.js + React UI]
    UI --> API[Next.js REST API Routes]
    API --> LOG[Exposure Log API]
    API --> AI[AI Triage and PPE API]
    LOG --> DB[(data/weld-logs.json)]
    AI --> KEY{Gemini key configured?}
    KEY -->|Yes| G[Google Gemini API]
    KEY -->|No| R[Rule-based fallback]
    classDef teal fill:#99F6E4,stroke:#0F766E,color:#111827;
    classDef blue fill:#BAE6FD,stroke:#0369A1,color:#111827;
    classDef purple fill:#DDD6FE,stroke:#7C3AED,color:#111827;
    classDef amber fill:#FDE68A,stroke:#B45309,color:#111827;
    class U,UI teal;
    class API,LOG,DB blue;
    class AI,KEY,G purple;
    class R amber;
```

The browser interacts with the Next.js application. Server-side API routes handle log persistence and AI requests. React Context (`WeldSafetyContext`) transfers PPE recommendations into the new shift log form.

The diagram describes the architecture documented in the project README; it is not a runtime security audit.

## 05 · Technology stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Full-stack framework | Next.js 15 (App Router) | Pages and backend route handlers |
| Frontend | React 19 + TypeScript | UI and typed application code |
| Styling | Tailwind CSS | Responsive layouts using Flexbox and Grid |
| State management | React Hooks + Context API | Component state and shared PPE data |
| AI integration | Google Gemini via `@google/genai` | Symptom triage and PPE guidance |
| Local persistence | `data/weld-logs.json` | File-based exposure log storage |

Hooks used include `useState`, `useEffect`, `useMemo`, `useCallback`, `createContext` and `useContext`.

## 06 · Routes and API reference

### Frontend pages

| Route | Page |
| :--- | :--- |
| `/` | Safety overview |
| `/logs` | Exposure log list and entry workflow |
| `/logs/[id]` | Individual exposure record |
| `/triage` | Eye and fume symptom triage |
| `/ppe-guide` | PPE and lens shade advisor |

### Backend endpoints

| Endpoint | Responsibility |
| :--- | :--- |
| `/api/logs` | Exposure log collection |
| `/api/logs/[id]` | Individual exposure record operations |
| `/api/ai/triage` | AI-assisted symptom triage |
| `/api/ai/ppe-recommend` | AI-assisted PPE recommendations |

The log API supports create, read, update and delete (CRUD) workflows. Consult the route handlers for exact HTTP methods, request fields and response schemas.

## 07 · Configuration

| Environment variable | Example | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | *(your private key)* | Enables Gemini integration; optional for documented fallback mode. |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Model configured by the original project. |

Only placeholders belong in `.env.example`. Real credentials belong in `.env.local` or a deployment platform's protected server-side environment settings.

<a id="troubleshooting"></a>

## 08 · Troubleshooting

| Problem | What to check |
| :--- | :--- |
| `npm` or `node` not recognised | Install Node.js, reopen the terminal and check versions. |
| `package.json` not found | Open the project root, not its parent directory. |
| Port 3000 is busy | Use the URL printed by Next.js, or try `npm run dev -- --port 3001`. |
| Missing API key / fallback mode | Check `.env.local`, the variable name and restart the server. |
| Gemini authentication error (401/403) | Check key activation, validity, API permissions and project settings in Google AI Studio. |
| Gemini quota/rate limit (429) | Check quota, usage and billing; avoid repeated requests. |
| Model unavailable (404) | Check `GEMINI_MODEL` and model availability for your project. |
| Logs fail to save | Verify that the app can write to its local data directory and inspect terminal errors. |

## 09 · Security, privacy & deployment notes

> [!WARNING]
> Shift records and symptom details can contain sensitive worker health information. Use fictional records for demonstrations. Do not submit identifying worker data to Gemini without appropriate permission, safeguards and a review of the provider's data terms.

- A private server-side API key prevents directly exposing that credential to the browser, but it does not prevent abuse of an unprotected public API endpoint. Add authentication, authorization, rate limiting and appropriate validation before public deployment.
- The JSON file is suitable for a local prototype. Many serverless platforms have non-persistent or read-only application filesystems. Use a durable database with access controls and backups before relying on hosted log storage.
- PPE guidance references ANSI Z87.1 / AWS F2.2 and OSHA-related rules in the project description. Verify recommendations against applicable current standards, actual exposure assessments and qualified safety professionals. Respirator suitability depends on more than welding process or metal type alone.
- Do not treat AI output as a substitute for medical care, professional industrial hygiene assessment or required protective equipment.

## 10 · Official resources

- [Next.js 15 documentation](https://nextjs.org/docs/15)
- [Google AI Studio API key management](https://aistudio.google.com/apikey)
- [Gemini API key documentation](https://ai.google.dev/gemini-api/docs/api-key)
- [React documentation](https://react.dev/)
- [Tailwind CSS documentation](https://tailwindcss.com/docs)

Found an issue? Use the repository's **Issues** tab if enabled. Describe the problem, steps to reproduce it and relevant error messages with credentials and personal information removed.

---

<div align="center">

### 🛡️ WeldGuard AI

**Safer shifts begin with better awareness.**

If this project is useful to you, consider giving the repository a ⭐.

</div>
