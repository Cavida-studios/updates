# Cavida Gemeentehuis 2.0.2 (Test)

- Read the municipal settings revision separately so a missing first export value cannot abort a fresh installation.
- Verify stored settings against the SQL revision and audit history, including when an export returns only the payload.
- Report the failing startup stage with a safe diagnostic code and keep existing settings intact on invalid or conflicting reads.

Local startup, MariaDB migration, restart, permission and central version checks passed. FiveM export transport was simulated. Live server validation is pending.

# Cavida Gemeentehuis 2.0.1 (Test)

- Track salary withdrawals by unique bank reference and hold uncertain credits or tax debits for reconciliation.
- Bind deferred payroll to the intended character and support optional GKS payslips with an in-game fallback.
- Recheck recipients, banking availability, business access and grant eligibility before financial operations.
- Clear stale AV Laptop and GKS Phone sessions, restore input focus and recheck permissions after resource or character changes.
- Validate Kartik MDT responses, dossier replies, attachment access and delayed reminders before delivery.
- Recheck VMS addresses, vehicle ownership and AV policy numbers before approving requests or sending policy confirmations.
- Fix counter eligibility, nearby document sharing and task updates. Accept Dutch form text up to the stated character limits.
- Use only the dedicated server credential for the optional municipal AI guide.

Local tests passed with Lua, MariaDB, Chromium and the central version checker. Live FiveM and external provider checks are pending. Grant payments are disabled by default.

# Cavida Gemeentehuis 2.0.0 (Test)

- Add a personal dashboard with cross-category search, task and reply filters, notices, saved shortcuts and a dark theme.
- Configure access by job grade and validate each staff action and dossier category on the server.
- Assign cases, record deadlines and priorities, and send recurring reminders for overdue work.
- Add private notes, two-way case messages, text attachments, reply templates and separate AV Mail and GKS notifications.
- Read names and contact details from Kartik MDT v2 when available and limit municipal history to authorized sections.
- Manage business registrations, permits, suspensions, warnings and linked inspections. Share approved documents with a nearby player.
- Add counter hours, numbered tickets and staff calls while keeping salary collection available at the clerk.
- Report monthly tax and grant activity, accept payment deferral requests and support optional two-person grant payments with a separate case reviewer.
- Capture server-verified coordinates for development tasks and preserve settings and municipal records on upgrade.

Local tests passed with Lua, MariaDB, Chromium and the central version checker. Live FiveM and external provider checks are pending. Grant payments are disabled by default.

# Cavida Gemeentehuis 1.3.0 (Test)

- Provide the full municipal staff workspace without a laptop when AV Laptop is offline.
- Switch automatically to the AV Laptop app when available, hide the standalone command and reject stale sessions on the server.
- Allow verified employees to work at the municipal counter while AV Laptop is running without Custom Apps.
- Replace both rows of staff navigation buttons with a grouped category dropdown, pending case counts and keyboard navigation.

Local Lua, MariaDB, Chromium and central version-checker tests passed with simulated external providers. Live FiveM and provider validation is pending.

# Cavida Gemeentehuis 1.2.0 (Test)

- Run municipal services on GKS Phone and AV Laptop without requiring the Cavida Desktop or its management app.
- Add an independent in-game administrator menu for staff access, email, budgets, public articles, services and the payroll clerk.
- Let administrators place the payroll clerk at their current server-verified position or enter coordinates manually.
- Import existing municipal settings once, preserve the original records and save revisions and audit entries together in SQL.
- Show archived municipal messages to the owning character on the phone and keep staff actions exclusive to AV Laptop.

Local Lua, MariaDB, Chromium and central version-checker tests passed with simulated external providers. Live FiveM and provider validation is pending.

# Cavida Gemeentehuis 1.1.1 (Test)

- Use the municipal AV Mail inbox and a separate sender by default for new installations and upgrades without saved mail settings.
- Document domain ownership, mailbox access and pending delivery for existing installations.

Local Lua, MariaDB, Chromium and central version-checker tests passed with simulated external providers. Live FiveM and provider validation is pending.

# Cavida Gemeentehuis 1.1.0 (Test)

- Remove the radial menu and restrict salary collection to a server-verified municipal clerk with phone GPS directions.
- Integrate business plans, drafts, team invitations, amendments and registration decisions into the resident portal.
- Add a job-restricted AV Laptop workspace for municipal requests, civil records, addresses and appointments.
- Show AK47 Banking tax debt and selected budgets alongside the business register, inspections, court preparation and optional development tasks.
- Store decisions and delivery jobs together in SQL and notify staff through AV Mail and residents through GKS Phone.

Local Lua, MariaDB, Chromium and central version-checker tests passed with simulated external providers. Live FiveM and provider validation is pending.

# Cavida Gemeentehuis 1.0.17 (Test)

- Add a dedicated housing page backed by VMS Housing ownership, rental and permitted billing data.
- Open the native VMS marketplace and property management menus through authenticated municipal app actions.
- Verify registered housing addresses against VMS at submission and staff approval while preserving existing municipal records.
- Support VMS property and agency tax rules through the existing municipal payment system and retain the AddTax export.

Local SQL, VMS export contract, responsive browser workflows, native menu route and central version-checker tests passed. Live VMS Housing and FiveM validation pending.

# Cavida Gemeentehuis 1.0.16 (Test)

- Introduce an original responsive municipal interface with a distinct Cavida colour palette, typography, navigation and application icon.
- Separate the home dashboard, vehicle insurance, finances, personal dossiers, service forms and staff work queue with focused data requests.
- Display verified AV Dealerships policies without duplicate records, and accept optional municipal registration requests only for active policies.
- Refresh public guidance, keep customised articles, and hide unavailable optional assistance from the main interface.

Local SQL, desktop and phone browser workflows, AV bridge-parent handshake and central version-checker tests passed. Live AV Dealerships and FiveM validation pending.

# Cavida Gemeentehuis 1.0.15 (Test)

- Use AV Dealerships as the authoritative source for vehicle insurance status, policy details and renewal costs.
- Verify active coverage and current vehicle ownership before automatically or manually approving a municipal insurance request.
- Show live AV policy status in the vehicle overview and preserve existing municipal applications and notifications.

Local SQL, callback, browser and central version-checker tests passed. Live AV Dealerships and FiveM validation pending.

# Cavida Gemeentehuis 1.0.14 (Test)

- Open the municipality directly from the ox_lib radial menu using its own acknowledged NUI window.
- Isolate direct, phone and Desktop sessions and release NUI focus when closing or restarting the resource.
- Preserve the tax, banking, insurance and municipal workflows introduced in earlier versions.

Local checks passed. Live FiveM and AK47 Banking validation pending.

# Cavida Gemeentehuis 1.0.13 (Test)

- Restore the global ox_lib radial menu entry using the Cavida Bridge direct app host.
- Register personal and company property tax assessments through the municipal AddTax export.
- Pay municipal assessments from AK47 Banking accounts, settle the city treasury, and display authenticated credit score, card, loan and tax summaries.
- Retain the AV Laptop and GKS Phone app hosts.

Local checks passed. Live FiveM and AK47 Banking validation pending.

# Cavida Gemeentehuis 1.0.0

- Add the municipal service desk and public guide to Cavida Desktop.
- Route applications and guide questions through a bounded AI assistant using the shared MEOS credential.
- Restore insurance and civic application categories, and verify vehicle ownership for insurance requests.
- Add a dedicated guide chat with contextual follow-up questions and visible availability.
- Migrate municipal records and eligible legacy messages without discarding source records.
