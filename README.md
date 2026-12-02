## RaktSetu

RaktSetu is a blood donation and request coordination web app. It connects people who need blood with nearby, compatible, eligible donors, and gives donors, seekers, and approved hospital partners tools to manage requests and donation activity. The interface supports English and Hindi.

> **Emergency use:** RaktSetu helps people coordinate. It does not replace emergency medical care, a hospital blood bank, or clinical advice. In an emergency, contact local emergency services and nearby hospitals directly.

## What it includes

- Firebase email/password authentication, profile setup, and guest emergency requests
- Seeker workflows for creating and tracking requests, including recurring requests and request status timelines
- Donor profiles with blood group, availability, location, donation history, eligibility checks, quiet hours, and emergency preferences
- Donor matching that considers blood compatibility, distance, availability, eligibility, and (when contacting donors) their schedules
- Donor contact details kept hidden until the donor accepts a request
- Hospital partner registration with admin approval; verified hospital tools for critical request verification, donor verification, and donation camps
- Blood stock and camp listings, notifications, request tracking, and administrative tools
- Donor cards, donation stamps, impact summaries, referrals, and account/family-member support
- English/Hindi interface, accessibility and appearance options, help content, and onboarding tours
- API security headers, request rate limits, Firebase ID-token verification, and audit logging

## Project structure

```text
.
├── frontend/                 # React 19 + Vite client
│   ├── src/
│   │   ├── pages/            # Landing, dashboard, requests, donors, camps, stock, etc.
│   │   ├── components/       # Shared UI and donor-card components
│   │   ├── context/          # Authentication and refresh state
│   │   └── firebase.js       # Firebase web client setup
│   └── e2e/                  # Browser tests and test runner
├── backend/                  # Express API
│   ├── routes/               # Auth, donor, request, camp, stock, card, and admin APIs
│   ├── models/               # MongoDB/Mongoose models
│   ├── middleware/           # Authentication, authorization, security, and gates
│   └── utils/                 # Matching, lifecycle, reminders, and domain rules
├── start-raktsetu.bat        # Windows local development launcher
└── UPDATE-v2.1d.md           # Notes for the v2.1d update
```

## Requirements

- Node.js 22 recommended, with npm
- A MongoDB database (MongoDB Atlas works)
- A Firebase project with Email/Password Authentication enabled
- For live donor matching, geolocation, and full workflows, a configured backend and Firebase project

## Configure Firebase and MongoDB

1. Create a Firebase project and enable **Authentication → Email/Password**.
2. Register a Firebase web app and collect its web configuration values.
3. Create a MongoDB database and a database user. Restrict the database network allowlist to the addresses that need access.
4. Copy the environment templates:

   ```powershell
   Copy-Item backend/.env.example backend/.env
   Copy-Item frontend/.env.example frontend/.env
   ```

5. Fill in `frontend/.env` with the Firebase web configuration and API URL:

   ```dotenv
   VITE_FIREBASE_API_KEY=...
   VITE_FIREBASE_AUTH_DOMAIN=...
   VITE_FIREBASE_PROJECT_ID=...
   VITE_FIREBASE_STORAGE_BUCKET=...
   VITE_FIREBASE_MESSAGING_SENDER_ID=...
   VITE_FIREBASE_APP_ID=...
   VITE_API_BASE_URL=http://localhost:5000
   ```

6. Fill in `backend/.env`:

   ```dotenv
   MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database>?retryWrites=true&w=majority
   PORT=5000
   FIREBASE_SERVICE_ACCOUNT_JSON=<service-account-json-on-one-line>
   CORS_ORIGIN=http://localhost:5173
   ```

   `FIREBASE_SERVICE_ACCOUNT_JSON` is the complete Firebase Admin service-account JSON on one line. Optional settings include `GMAIL_USER` and `GMAIL_APP_PASSWORD` for email notifications, `ADMIN_UIDS` for comma-separated Firebase user IDs with admin access, and `TRUST_PROXY` when deployed behind a proxy. Configure `CORS_ORIGIN` with the exact frontend origin or comma-separated allowed origins.

**Keep secrets private.** Never commit `.env` files, Firebase service-account keys, database credentials, or Gmail app passwords. The service-account JSON and database URI belong only in the backend environment. Use your hosting provider's secret/environment-variable settings in production.

## Run locally

Install dependencies in both applications:

```powershell
cd backend
npm install
cd ../frontend
npm install
```

Start each server in its own terminal from the project root:

```powershell
cd backend
npm run dev
```

```powershell
cd frontend
npm run dev
```

Open the Vite URL, normally <http://localhost:5173>. The API listens on port `5000` by default. On Windows, `start-raktsetu.bat` starts both development servers and opens the frontend.

The backend connects to MongoDB before it starts listening. Firebase authentication routes that verify ID tokens need a valid Firebase Admin service account. Email sending is skipped when Gmail credentials are not configured.

## Build and checks

From `frontend/`:

```bash
npm run build
npm run lint
```

The browser test suite has its own package under `frontend/e2e/`:

```bash
cd frontend/e2e
npm install
npm test
```

The browser test runner may use a locally installed Chrome/Chromium or its optional bundled Chromium package. Tests use Firebase stubs for browser flows and do not replace end-to-end verification against a configured Firebase and MongoDB environment.

## Deploy

The repository includes `backend/render.yaml` for the Render API service and `frontend/vercel.json` for the Vercel frontend.

1. Deploy `backend/` as a Node web service. Use `npm install` to build and `npm start` to run it. Set `MONGODB_URI`, `FIREBASE_SERVICE_ACCOUNT_JSON`, and `CORS_ORIGIN` in the service environment. Set `TRUST_PROXY=1` when the service runs behind one trusted reverse proxy.
2. Deploy `frontend/` as a Vite project. Set the six `VITE_FIREBASE_*` values and `VITE_API_BASE_URL` to the deployed API URL, then build with `npm run build`.
3. Add the deployed frontend hostname to Firebase Authentication's authorized domains.
4. Ensure the MongoDB network policy allows the backend host to connect, and keep all credentials in the providers' secret settings.

Free hosting plans can sleep or have usage limits, which may delay API responses and background maintenance. Review the hosting provider's current behavior before relying on it for urgent requests.

## Important operational notes

- Donor matching depends on accurate blood group, location, availability, and donation-history data. The platform's matching result is not a medical compatibility determination; confirm clinical requirements with qualified medical staff.
- Email verification is required for donor discoverability/contact and hospital actions. Hospital tools also require admin approval. Critical requests can require hospital verification before donor contact.
- Location access is used for nearby donor matching. Users control their donor availability and schedule preferences.
- API rate limits are held in memory and reset when the backend restarts. They are basic abuse controls, not a substitute for production monitoring or a distributed rate-limit store.
- Configure and verify backups for MongoDB and any deployed data store before operating a production instance.

## Technology

- Frontend: React 19, Vite, React Router, Firebase Web SDK, Leaflet/React Leaflet, Recharts, Motion, and Lucide
- Backend: Node.js, Express, MongoDB, and Mongoose
- Identity: Firebase Authentication in the browser; Firebase Admin verifies ID tokens in the API
- Deployment examples: Vercel for the frontend and Render for the backend
