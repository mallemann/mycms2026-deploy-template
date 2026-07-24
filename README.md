# MyCMS2026

A lightweight, file-based CMS (Collaboration and Content Management System) built on ASP.NET Core / Razor Pages. No database required — all data is stored as JSON files in `App_Data/`.
For Teams to collaborate on Projects, Tasks, Meetings, OKRs, Files.

![MyCMS2026 Dashboard](TopIMG.png)

---

## Features

- **Navigation builder** — compose pages from widgets via a drag-and-drop-style admin
- **Widgets** — Home, HTML pages, Tasks (ToDo), Meetings, Projects, OKR, Downloads, Vault, Search, Timeline
- **Projects** — with journal entries that support file attachments
- **User management** — role-based access (Public / Member / Administrator + custom roles)
- **Activity log** — tracks logins and page visits per user (Administrators excluded)
- **Image upload** — TinyMCE editor with integrated image management
- **Weekly mail / reporting** — configurable digest emails via SMTP
- **PWA ready** — installable as a progressive web app
- **IIS subdirectory support** — runs cleanly under a path prefix (e.g. `/mycms2026/`)
- **First-run setup wizard** — configure site name, admin account and optional demo data on first launch

---

## Requirements

- Windows Server with IIS (or any host supporting ASP.NET Core 8)
- .NET 8 Runtime
- Write access to the `App_Data/` directory

---

## Resilience

All data is stored as JSON files under `App_Data/`. Files attached to tasks and meetings are kept in `App_Data/uploads/` in a subfolder named after the task or meeting number. This makes it straightforward to build import tools that migrate metadata and attachments to any other system. All data is human-readable and manageable without MyCMS.

## Installation

### 1. Download

Download or clone this repository and copy the contents to your web server directory (e.g. `C:\inetpub\wwwroot\mycms2026\`).

### 2. IIS Configuration

Create a new IIS application pointing to the folder. Set the application pool to:
- **.NET CLR version:** No Managed Code
- **Managed pipeline mode:** Integrated

Ensure the application pool identity has **write access** to the `App_Data/` folder.

### 3. First Launch

Open the application in your browser. The **setup wizard** starts automatically on first launch:

1. Enter your **site name** and **base URL** (used for links in emails)
2. Create the **administrator account**
3. Optionally load **demo data** to start with a pre-configured navigation and sample content
4. Click **Complete setup** — you are redirected to the login page

### 4. Optional: SMTP Configuration

After login, go to **Admin → Site Configuration** to configure your SMTP server for email delivery.

---

## Subdirectory Deployment

If you deploy under a subdirectory (e.g. `https://example.com/mycms/`), create the folder as an **IIS Application** (not just a virtual directory). IIS will then automatically pass the path prefix to the app — no changes to `web.config` or `appsettings.json` required.

If for some reason the path prefix is not passed automatically, you can set it explicitly in `appsettings.json`:

```json
"PathBase": "/mycms"
```

---

## Directory Structure

```
App_Data/
  site.json          ← Site configuration (title, base URL, SMTP)
  navigation.json    ← Navigation structure
  users.json         ← User accounts (created by setup wizard)
  roles.json         ← Custom roles
  gruppen.json       ← Groups / classes
  todos.json         ← Tasks (ToDo widget)
  meetings.json      ← Meetings
  okrs.json          ← OKRs
  downloads.json     ← Downloads widget entries
  kontexts.json      ← Project contexts
  weeklymail.json    ← Weekly mail / digest configuration
  activity-log.json  ← Per-user login and page-visit log
  pages/             ← HTML page content
  uploads/images/    ← Uploaded images
  demo/              ← Optional demo data (copied on setup if requested)
wwwroot/
  css/               ← Stylesheets
  js/                ← Scripts
  images/            ← App icons and static images
  manifest.json      ← PWA manifest
web.config
appsettings.json
```

All `App_Data/*.json` files are created automatically by the app (mostly during the setup wizard) — they don't ship with the release.

`App_Data/` is not overwritten on re-deploy — your content and configuration survive updates.

---

## Updating

1. Copy all files **except `App_Data/`** to your server
2. Restart the IIS application pool or user app_offline.html to force restart

## Reset

1. Delete all files in APP_Data beside App_Data/demo
2. Navigate to your URL, the setup Process starts again

## Backup

1. Just copy all Files from App_Data 
---

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) — free for noncommercial use (personal, educational, nonprofit, government). Commercial use requires a separate license from the copyright holder.
