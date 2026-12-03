# Atlas Trade Finance — Neon Dark Multi-page Application

## Architecture
This is a multi-page application built with:
- **HTML** for page structure (`index.html`, `register.html`, and separate workspace pages)
- **CSS** for the responsive neon-dark visual theme (`assets/css/styles.css`)
- **Vanilla JavaScript** for validation, authentication, role checks, LocalStorage persistence, workflows and UI behaviour (`assets/js/app.js`)

No React, Node, Spring Boot, or backend framework is required.

## Run
1. Extract the ZIP.
2. Open the folder in VS Code.
3. Run `index.html` using the Live Server extension, or open it directly in a modern browser.
4. Sign in with the demo administrator:
   - Email: `admin@trade.com`
   - Password: `Admin@123`
5. Register Importer, Exporter and Banker accounts.
6. Sign in as Admin and approve the registrations.
7. Sign out and test each role.

## Pages
- `index.html` — Sign in
- `register.html` — Registration
- `overview.html` — Role dashboard
- `approvals.html` — Admin approval queue
- `users.html` — Admin user management
- `new-trade.html` — Importer trade application form
- `applications.html` — Trade application list and banker decisions
- `documents.html` — Document upload/download
- `instruments.html` — LC / BG instrument register and banker issuance
- `payments.html` — Payment records
- `claims.html` — BG claim register
- `shipments.html` — Shipment milestone updates
- `notifications.html` — Notifications
- `profile.html` — Profile and password update
- `reports.html` — Summary, CSV export, JSON backup/restore
- `audit.html` — Audit log

## Layout fix in this version
The workspace shell now wraps the sidebar and main content in a flex container. This prevents the sidebar and content area from stacking vertically. The modal overlay is hidden by default and is only displayed when a detail dialog is opened.

## Demo workflow
1. A new user registers as Importer, Exporter or Banker.
2. Admin approves/rejects the account.
3. Importer creates a trade application.
4. Banker reviews and approves/rejects it.
5. Banker issues an LC or BG for an approved application.
6. Users upload supporting documents, track shipment updates and record payment status.
7. Banker can update BG claim status.
8. Admin can inspect users, applications, reports and audit events.

## Important limitations
This is a frontend learning/demo application. LocalStorage and sessionStorage are browser-local and are not a secure database. Credentials are stored in browser storage, role checks run in client-side JavaScript, and the application does not connect to real banks, SWIFT, payment gateways, customs, or external verification services. Do not use real customer data or credentials. For production, add a secure backend, database, server-side authorisation, password hashing, encrypted file storage, audit controls and bank integrations.
