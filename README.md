# BeforeWe‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-2563eb?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-ea580c?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-9333ea?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-dc2626?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

*Your all‑in‑one personal planning suite for individuals, teams, and enterprises.*

---

## Overview

**BeforeWe‑Planner** is a modern, extensible planning application that helps you capture ideas, organise tasks, and visualise progress before you start any project. Built with a clean, component‑based architecture, it runs on Windows, macOS, and Linux, and can be deployed as a desktop client, a web app, or a self‑hosted service.

The core philosophy of BeforeWe‑Planner is **“plan first, act later.”** By providing a flexible hierarchy of notebooks, boards, and timelines, the tool encourages users to think through requirements, dependencies, and risks before any development or execution begins. Whether you are a solo freelancer sketching out a new product, a product manager coordinating a cross‑functional launch, or an enterprise looking for a compliant planning platform, BeforeWe‑Planner offers the right balance of simplicity and power.

Key design goals include:

* **Intuitive UI** – Minimal learning curve with drag‑and‑drop interactions and contextual tooltips.
* **Data sovereignty** – All data is stored locally by default, with optional encrypted cloud sync.
* **Extensibility** – Plugin system, RESTful API, and webhooks enable deep integrations.
* **Accessibility** – WCAG 2.1 AA compliance, keyboard navigation, and screen‑reader support.
* **Open source transparency** – Fully audited source code under the MIT License.

---

## Key Features

- **Hierarchical Notebooks & Pages**
 - Unlimited nesting of notebooks, sections, and pages.
 - Rich‑text editor with markdown support, tables, code blocks, and LaTeX rendering.

- **Kanban‑Style Boards**
 - Customisable columns, swim‑lanes, and card templates.
 - Real‑time collaboration with conflict‑free replicated data types (CRDT).

- **Timeline & Gantt Views**
 - Drag‑to‑schedule tasks, set dependencies, and auto‑calculate critical paths.
 - Export to PDF, CSV, or iCal for external reporting.

- **Goal‑Setting & OKR Tracking**
 - Define Objectives, Key Results, and progress percentages.
 - Automatic quarterly roll‑overs and historical analytics.

- **Resource & Budget Management**
 - Allocate people, equipment, and cost centres to tasks.
 - Visual budget heatmaps and variance alerts.

- **Advanced Search & Filters**
 - Full‑text indexing with Boolean operators, tag‑based faceting, and saved queries.

- **Automation & Scripting**
 - Built‑in scripting console (JavaScript/TypeScript) for custom actions.
 - Scheduler for recurring tasks, reminders, and email notifications.

- **Security & Permissions**
 - Role‑based access control (RBAC) with granular read/write rights.
 - End‑to‑end encryption for cloud sync, optional two‑factor authentication.

- **Integrations**
 - Native connectors for GitHub, Jira, Slack, Microsoft Teams, and Google Workspace.
 - Webhook framework for third‑party event handling.

- **Offline‑First Experience**
 - Local SQLite database with automatic background sync when connectivity returns.

---

## Configuration

### Prerequisites

| Component | Minimum Version | Notes |
|-----------|----------------|-------|
| Node.js | 18.x LTS | Required for building from source. |
| npm / Yarn| 9.x | Yarn is recommended for deterministic lockfiles. |
| Python | 3.9+ | Only needed for optional documentation generation. |
| SQLite | 3.35+ | Embedded, no external installation required. |
| Docker (optional) | 20.10+ | For containerised deployment. |

### Environment Variables

Create a `.env` file in the project root (the file is ignored by Git). The most common variables are:

```dotenv
# Server configuration
PORT=8080
HOST=0.0.0.0

# Security
JWT_SECRET=your‑very‑strong‑secret‑here
ENCRYPTION_KEY=32‑byte‑base64‑string

# Optional third‑party credentials
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
GITHUB_APP_ID=123456
GITHUB_PRIVATE_KEY=-----BEGIN RSA PRIVATE KEY-----
...
```

### Database Setup

By default, BeforeWe‑Planner uses an embedded SQLite file located at `data/planner.db`. To migrate to PostgreSQL or MySQL, set the `DATABASE_URL` variable:

```dotenv
DATABASE_URL=postgresql://user:password@localhost:5432/beforewe_planner
```

Run the migration scripts:

```bash
npm run db:migrate
```

### Plugin System

Plugins are discovered automatically from the `plugins/` directory. Each plugin must export a manifest (`plugin.json`) describing its name, version, required permissions, and entry point. Example manifest:

```json
{
 "name": "GitHub Sync",
 "version": "1.2.0",
 "description": "Synchronises issues and pull‑requests with GitHub.",
 "entry": "index.js",
 "permissions": ["read:repo", "write:repo"]
}
```

After adding a new plugin, restart the server and enable it via the **Admin → Plugins** UI.

---

## Usage Steps

### 1. Installation

#### From Source

```bash
git clone https://github.com/your‑org/BeforeWe-Planner.git
cd BeforeWe-Planner
npm ci # Install exact dependencies
npm run build # Compile TypeScript and bundle assets
npm start # Launch the development server (http://localhost:8080)
```

#### Docker (Recommended for Production)

```bash
docker pull your‑org/beforewe-planner:latest
docker run -d \
 -p 8080:8080 \
 -v $(pwd)/data:/app/data \
 -e JWT_SECRET=super‑secret \
 your‑org/beforewe-planner:latest
```

### 2. First‑Run Wizard

When you open the application for the first time, a wizard guides you through:

1. **Creating an admin account** – Username, email, strong password, and optional 2FA.
2. **Selecting a storage backend** – SQLite (default) or external PostgreSQL/MySQL.
3. **Enabling optional modules** – e.g., Slack notifications, budget tracking.

Complete the wizard and you will be redirected to the main dashboard.

### 3. Building Your Planning Workspace

1. **Create a Notebook** – Click **+ New Notebook**, give it a title (e.g., “Product Launch Q4”).
2. **Add Sections & Pages** – Inside the notebook, add sections such as “Market Research”, “Feature Specification”, and “Risk Register”.
3. **Populate with Content** – Use the rich‑text editor to embed images, diagrams, or embed live code snippets.
4. **Generate a Board** – From any page, click **Convert to Board** to visualise tasks as cards. Drag cards between columns to update status.

### 4. Setting Up Timelines

1. Open the **Timeline** view from the notebook toolbar.
2. Click **Add Task**, fill in start/end dates, assign owners, and set dependencies (e.g., “Design Mockups → Development”).
3. Adjust the time scale (day/week/month) to see macro‑level progress.

### 5. Collaboration

- **Invite Team Members** – From the **Team** tab, send invitation links.
- **Assign Roles** – Choose from Viewer, Editor, Manager, or Admin.
- **Live Editing** – Changes appear in real time; a presence indicator shows who is currently viewing the same page.

### 6. Automation

Open the **Automation Console** (⚙️ → Automation) and write a simple script:

```javascript
// Send a reminder when a task is due in 24h
on('task:dueSoon', ({ task }) => {
 sendEmail({
    to: task.assignee.email,
    subject: `Task "${task.title}" is due tomorrow`,
    body: `Please ensure the task is completed on time.`
 });
});
```

Save and enable the script; it will run automatically on the server.

### 7. Export & Reporting

- **Export a Notebook** – Click **Export → PDF** to generate a printable version.
- **Generate a Budget Report** – Navigate to **Analytics → Budget**, select the desired period, and export CSV.

---
