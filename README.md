# MediSaathi

**An Agentic AI-powered medication management companion for patients and caregivers.**

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

[Android build (Expo EAS)](https://expo.dev/accounts/doom828/projects/medisaathi/builds/15e50d0f-6756-4d54-b26b-94aff70415df) · [Installation](#installation-and-setup) · [Architecture](#system-architecture) · [Tech stack](#tech-stack)

## Overview

MediSaathi is a mobile-first healthcare companion designed to simplify everyday medication management, particularly for elderly patients and people managing multiple prescriptions. It brings medication schedules, dose tracking, stock reminders, caregiver coordination and AI-assisted guidance together in an accessible application.

Beyond reminders and conversational assistance, MediSaathi uses an AI agent to interpret medication-related context and propose supported actions. Sensitive changes remain subject to backend validation and explicit human approval.

## Problem statement

Managing multiple medicines can be challenging, especially when prescriptions have different dosages, schedules and refill requirements. Patients may forget doses, lose track of their remaining medicines or struggle to communicate their medication history to caregivers. Family members may also lack visibility into a patient's routine when they live apart.

MediSaathi addresses this complexity through a unified medication dashboard, scheduled reminders, adherence records, refill alerts, caregiver access and an AI companion, while preserving patient control over their information.

## Key features

| Feature | What it offers |
| --- | --- |
| Patient onboarding | Role selection, profile setup and language preferences |
| Medication management | Organize medicines, dosage instructions and scheduled times |
| Medication reminders | Support for scheduled reminders and upcoming doses |
| Patient dashboard | Daily medication overview, next dose and adherence summaries |
| Dose history | Review recorded doses and missed or skipped medication events |
| Refill alerts | Track medicine stock and highlight low-stock items |
| Caregiver access | Invitation-based linking and patient-approved access to medication information |
| Agentic AI companion | Context-aware assistance and tool-based action proposals using Google Gemini |
| Human-in-the-loop controls | Review, approve or reject proposed AI actions before execution |
| Accessible interface | Clear navigation, readable layouts and patient-focused interaction design |

## How Agentic AI works

MediSaathi's AI agent uses Gemini function calling to access supported application tools instead of relying exclusively on generated text.

1. The patient submits a request through the application.
2. The backend verifies the user's identity and permissions.
3. The agent retrieves authorized context and selects relevant tools.
4. Read-only operations return information; supported state-changing operations are proposed for approval.
5. If the user approves, the backend validates and executes the action. Rejected actions are not executed.

This design separates AI reasoning from authorization and data modification. The agent supports medication management and does not independently prescribe medicines or change prescribed treatment.

## System architecture

```mermaid
flowchart TD
    P[Patient] --> UI[React Native / Expo app]
    C[Caregiver] --> UI
    UI --> AUTH[Firebase Authentication]
    UI --> API[Express / TypeScript REST API]
    AUTH -->|ID token verification| API
    API --> DB[(Cloud Firestore)]
    API --> AGENT[Agent orchestrator]
    AGENT <-->|Function calling| GEMINI[Google Gemini]
    AGENT --> TOOLS[Authorized application tools]
    TOOLS -->|Read authorized data| DB
    AGENT --> PROPOSAL[Proposed action]
    PROPOSAL --> UI
    UI -->|Approve or reject| API
    API -->|Validated approved changes| DB
```

The diagram is a high-level logical view of the application. See the [backend documentation](server/README.md) and [agent documentation](server/agent/README.md) for implementation details.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Mobile and web | React Native, Expo, React Native Web |
| Language | TypeScript |
| Navigation | Expo Router |
| Styling and components | NativeWind, Tailwind CSS, React Native Paper, Lucide icons |
| Backend | Node.js, Express |
| Authentication and database | Firebase Authentication, Cloud Firestore, Firebase Admin SDK |
| AI | Google Gemini API, function calling, custom agent orchestration |
| Device capabilities | Expo Notifications, SQLite, SecureStore, speech recognition |
| Validation and testing | Zod, Vitest, Supertest, Firebase Emulators |
| Code quality and builds | ESLint, Prettier, GitHub Actions, Expo EAS |

## Project structure

```text
medisaathi/
├── assets/                  # Application assets
├── docs/                    # Project and team documentation
├── src/                     # Expo application
│   ├── app/                 # Expo Router screens and navigation
│   ├── components/          # Reusable UI components
│   └── types/               # Application types
├── server/                  # Express backend
│   ├── agent/               # Gemini agent and tool orchestration
│   └── src/                 # API, services and agent integration
├── .github/                 # CI and repository configuration
├── .env.example             # Client environment template
├── app.json                 # Expo application configuration
├── eas.json                 # EAS build profiles
├── package.json
└── README.md
```

## Installation and setup

### Prerequisites

- Node.js LTS (a supported release meeting the backend's Node.js 22.9+ requirement) and npm
- Git
- A Firebase project and backend credentials for connected functionality
- A Gemini API key and supported function-calling model for live AI functionality
- An Android development build for testing native features

### 1. Clone the repository and install dependencies

```bash
git clone https://github.com/GITHUBTANMAY2003/medisaathi.git
cd medisaathi
npm ci
```

Create the local environment file:

```powershell
# Windows PowerShell
Copy-Item .env.example .env.local
```

```bash
# macOS / Linux
cp .env.example .env.local
```

### 2. Configure the application

Update `.env.local` using the [environment template](.env.example).

| Variable | Purpose |
| --- | --- |
| `EXPO_PUBLIC_API_URL` | Express backend base URL, without a trailing slash |
| `EXPO_PUBLIC_WEB_URL` | Hosted web export URL for the History screen in preview/production builds; leave blank during normal development |

For the API URL, use `http://10.0.2.2:5000` for an Android emulator, `http://<backend-computer-LAN-IP>:5000` for a physical device on the same network, or the HTTPS URL of a deployed backend. For a browser on the backend computer, use `http://localhost:5000` and configure backend CORS if necessary.

### 3. Start the backend

In a separate terminal, from the repository root:

```bash
cd server
npm install
```

Create the backend environment file:

```powershell
Copy-Item .env.example .env
```

On macOS: `cp .env.example .env`

Configure `server/.env` using [server/.env.example](server/.env.example). Set the Firebase project ID, one of the supported Firebase credential options, and the Gemini API key and model for live AI requests.

```bash
npm run dev
```

The default backend port is `5000`. See the [backend README](server/README.md) for emulator testing, security rules and database configuration.

> Never commit `.env` files, service account keys or Gemini API credentials. Variables prefixed with `EXPO_PUBLIC_` are client-visible and must not contain secrets.

### 4. Start the frontend

From the repository root:

```bash
npx expo start
```

For a browser preview:

```bash
npm run web
```

The project uses native modules unavailable in Expo Go. Use a custom development build on your device for native functionality. Browser support for native features may differ from Android.

## Android application

**[View Android build on Expo](https://expo.dev/accounts/doom828/projects/medisaathi/builds/15e50d0f-6756-4d54-b26b-94aff70415df)**

The Expo build page provides build information and installation options where available. Access depends on the build’s distribution settings. Connected features require a configured backend.

Android packages are generated using Expo Application Services (EAS). The following command creates an internal preview build with appropriate Expo project access:

```bash
npx eas-cli@latest build -p android --profile preview
```

To generate a development client:

```bash
npx eas-cli@latest build -p android --profile development
```

## Security and responsible AI

- Protected API requests use Firebase identity tokens and server-side authorization.
- Caregiver access is granted through patient approval and can be revoked.
- Caregivers have read-only access to authorized medication records.
- AI-proposed state changes require explicit approval and backend validation.
- Service credentials and AI keys are kept on the backend.

MediSaathi is a medication management project, not a medical device or a substitute for professional medical advice. Users should follow prescriptions and consult qualified healthcare professionals about treatment decisions.

## Testing and code quality

The following commands validate the application and its web export:

```bash
npm run check
npx expo export -p web
```

The first command runs TypeScript checks, ESLint and Prettier. Use `npm run format` to fix formatting.

For backend checks, run from `server/`:

```bash
npm run typecheck
npm run test:offline
npm test
```

Firebase emulator tests require Java 21 or later. See the backend documentation for details.

## Future scope

MediSaathi provides a foundation for additional healthcare and medication-management capabilities. Potential extensions include:

- **Prescription digitization:** OCR-assisted extraction of medicine names, dosage instructions and schedules from prescriptions, with patient verification.
- **Multilingual and voice-first assistance:** broader regional language support and hands-free interactions for elderly patients.
- **Intelligent adherence insights:** analysis of medication-taking patterns to help patients and caregivers identify recurring missed doses.
- **Healthcare integration:** consent-based sharing of medication records with healthcare professionals and integration with supported pharmacy services.
- **Wearable integration:** medication reminders and confirmation through smartwatches and other supported devices.
- **Enhanced caregiver notifications:** configurable alerts for missed doses and refill needs, with patient-controlled permissions.

These are potential extensions to the existing application, not features claimed as currently implemented.

## Contributors

MediSaathi is a collaborative project created by a seven-member team. The [GitHub contributors page](https://github.com/GITHUBTANMAY2003/medisaathi/graphs/contributors) records contributions to the repository.

## Technical documentation

| Resource | Description |
| --- | --- |
| [Backend documentation](server/README.md) | API configuration, authentication, database and testing |
| [AI agent documentation](server/agent/README.md) | Agent orchestration, function calling and action approval |

---

**MediSaathi — making everyday medication management simpler, more accessible and more connected.**
