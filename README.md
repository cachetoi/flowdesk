# FlowDesk 0.1.0
An independent browser-local workflow automation portfolio prototype. All sample data is fictional. No dependencies, external fonts, APIs or paid services required. Node.js 20+ required for local server and tests.

## Start on Windows (PowerShell)
From this directory:
```powershell
node --version
npm.cmd test
npm.cmd run build
npm.cmd run dev
```
Open http://localhost:5173. Press Ctrl+C to stop the server.

## Demo walkthrough
Create a request in Purchasing, view it in Approvals, request changes (reason required), revise it in Requests, approve, start fulfillment and complete. Inspect Notifications and Audit history. Change a routing rule and submit another request. Filter the request register and export CSV. Reset under Routing rules.

## Publish
Create a new empty GitHub repository called flowdesk (no initial README), then:
```powershell
git init -b main
git add .
git commit -m "Initial FlowDesk portfolio prototype"
git remote add origin https://github.com/YOUR-USERNAME/flowdesk.git
git push -u origin main
```
Import the repo at https://vercel.com/new. Use Other framework, repository root, build command `npm run build`, output directory `public`. No environment variables needed. Vercel settings are also specified in vercel.json.

## Scope and limitations
All data lives in the current browser's localStorage; no backend, authentication, role enforcement, real email, cross-device synchronization or durable audit controls. Do not use for real sensitive data. Approver names are demo routing labels, not user accounts. Notifications are simulated. Accessibility-oriented semantic markup, keyboard controls and responsive layout are included; no formal WCAG conformance claim. Tests cover core business rules, not full browser or assistive technology testing. No third-party runtime dependencies. Source is not licensed for redistribution by default; add a license only if desired.

## Next release
Database with organization isolation and row-level security; authentication; server-side authorization and workflow transitions; durable event log; email delivery with retry/idempotency; configurable multi-step approvals; monitoring; accessibility testing; backups and privacy policy.
