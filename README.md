# ShramSethu Frontend Prototype

## Run locally

1. Extract the project ZIP.
2. Open the extracted `shramsethu` folder in VS Code.
3. Open Terminal in that folder and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the Vite URL shown in the terminal (normally `http://localhost:5173`).

## Demo navigation

- Select **Inspector** on the login screen and click **Sign in as Inspector** to open `/inspector/dashboard`.
- Select **Worker** and click **Sign in as Worker** to open `/worker`.
- The demo login is frontend-only: credentials are not validated and no backend authentication is connected.

## Worker portal

The Worker Dashboard includes dashboard overview, profile editing, demo card preview/download, scheme applications, application tracking, grievance submission, job search/apply/save, external resources, and help topics. Demo records are stored in browser local storage.

## Inspector portal

Inspector routes include dashboard, establishments, establishment details, inspection schedule, start inspection, checklist, document upload, compliance analysis, risk scorecard, human review, notices, notice generation, corrective actions, re-inspection, reports, grievances, messages, AI assistant, resources and settings. Navigation was adjusted so inspector screens render one page shell rather than nesting duplicate sidebars. Demo changes are local to the browser unless a screen explicitly uses a temporary interaction.

## Prototype limitation

This package is frontend-only. Authentication, AI responses, government scheme submissions, job/grievance submission to real services, document processing and official QR/card validation require backend/API integrations. The displayed sample records are illustrative and are not official government data.
# Shramsethu
