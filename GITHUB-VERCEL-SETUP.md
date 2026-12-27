# HUM Network HRMS — GitHub and Vercel setup

This is the latest integrated React + Vite review prototype. It includes Home Dashboard, Attendance & Leave, Payroll & Compensation, Talent Acquisition, Employee Records & Administration and Analytics & Reports. Unimplemented navigation entries remain placeholders. Analytics & Reports is the initial screen.

## Run locally

Use Node.js 22.12+ or 24 LTS and npm. In this folder:

```bash
npm ci
npm run dev
```

## Upload to your own GitHub account

1. Extract the archive. Create a new **private** GitHub repository (for example, `HNL-HRMS`).
2. From the repo, choose Add file → Upload files and upload the contents of the extracted folder, preserving the directory structure. The repository root must contain `package.json`, `vercel.json`, `src/`, and `public/`. Include the dotfiles if your uploader allows; Git CLI is the more reliable approach. Do not upload the ZIP alone, node_modules, dist, or any actual employee data.
3. Commit the files. Alternatively, for an empty repository, in the extracted project directory run the following commands, substituting your own repo URL:

```bash
git init
git add .
git commit -m "Initial HNL HRMS prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/HNL-HRMS.git
git push -u origin main
```

## Deploy on Vercel

In your own Vercel dashboard, select Add New → Project, import the private GitHub repository, then select Deploy. The included `vercel.json` defines these settings:

- Framework: Vite
- Build command: `npm run build:vercel`
- Output directory: `dist/client`
- Root directory: repository root
- No environment variables required for the demo.

## Build and tests

```bash
npm ci
npm run build:vercel
# All tests, including original Sites packaging tests (with the included hidden .openai folder):
npm run build
node --test tests/*.test.mjs
```

This export removes the prior private managed-site project association and retains the local mock-data workflow. It is a stakeholder review prototype only: no production login, backend, employee database, actual approvals, payroll, biometric integration or production-grade authorization is implemented. All demonstration records are fictional; local browser storage is not a secure database. Keep the source private and use no real employee data in the preview.
