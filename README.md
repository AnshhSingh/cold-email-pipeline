# Cold Outreach Automation (n8n + Gmail + Google Sheets)

An automated, anti-spam cold-outreach pipeline built on **n8n**, **Gmail**, **Google Sheets**, and **Hunter.io / Apollo CSV** which actually worked for me to get me some interviews.

## Workflows

1. **Lead Intake & Draft Creator** (`Create Gmail Drafts & Queue Cloud Sending.json`) — Imports leads from Apollo CSV and/or Hunter.io, deduplicates and caps contacts per company, attaches your resume PDF, and queues Gmail drafts in Google Sheets.
2. **Anti-Spam Daily Sender** (`Send Queued Gmail Drafts (Anti-Spam Daily Sender).json`) — Sends queued Gmail drafts on weekdays with daily limits, per-company cooldowns, randomized delays, and rate-limit circuit breakers.

## Quick Start

1. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Set `N8N_ENCRYPTION_KEY`, `HUNTER_API_KEY`, and `GOOGLE_SHEET_ID` in `.env` (optional: tune batch limits and timezone).

2. **Add your outreach profile & resume**
   ```bash
   cp config/outreach.example.json config/outreach.json
   ```
   Edit `config/outreach.json` with your name, role, portfolio link, phone, and email template, and place your PDF at `config/resume.pdf`. Both files are gitignored and mounted read-only into n8n at `/data/config`.

3. **Run n8n & import workflows**
   ```bash
   docker compose up -d
   ```
   Open `http://localhost:5678`, import both workflow JSON files, and connect your **Google Sheets OAuth2** and **Gmail OAuth2** credentials.

## Google Sheet Schema (`Sheet1`)

Import [`master_sheet.example.csv`](master_sheet.example.csv) into a new Google Sheet (**File → Import → Upload**) to get started with the required columns (delete the sample rows before running).

| Column | Header | Purpose |
| :--- | :--- | :--- |
| A | `Company` | Company name |
| B | `Name` | Contact full name |
| C | `Email_id` | Lowercase contact email |
| D | `Status` | `PENDING` → `DRAFTING` → `QUEUED` → `SENT` (or `DRAFT_ERROR` / `DRAFT_MISSING`) |
| E | `Domain` | Normalized company domain |
| F | `Email_Thread_ID` | Gmail Draft ID (`r...`) when queued, or Thread/Message ID when sent |
| G | `Followup_Status` | Role priority tag (`EXEC:`, `ENG:`, `MGMT:`, `HR:`) or `SENT_YYYY-MM-DD` |

## Built-In Guardrails

- **Zero guessed emails**: Only verified emails from Apollo CSV or Hunter.io (`confidence >= 75`, `type=personal`, `it/executive` departments); skips domains already in the sheet to save Hunter credits.
- **Role prioritization & company caps**: Ranks executives and engineers first; limits active contacts per company and enforces a 3-day cooldown between sends to the same domain.
- **Deliverability protection**: Blocks generic/role inboxes (`info@`, `hr@`, `sales@`, etc.), limits emails to 1 link max, adds a 31–40s random delay between sends, and halts immediately on Gmail `429`/quota errors.

### Best of Luck!