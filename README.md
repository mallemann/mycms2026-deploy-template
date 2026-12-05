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
- **Optional AI chatbot** (`wChatBot`) — embeds a protected MasBot chatbot as a page; requires a MasBot account (see [Optional: MasBot chatbot](#5-optional-masbot-chatbot))

---

## Requirements

- Windows Server with IIS (or any host supporting ASP.NET Core 10)
- .NET 10 Runtime — on IIS install the **ASP.NET Core 10 Hosting Bundle** (since December 2026; earlier versions of MyCMS2026 used .NET 8)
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

Ensure the application pool identity has **write access** to the `App_Data/` folder — see [Troubleshooting → App_Data permissions](#app_data-permissions) for the exact steps.

### 3. First Launch

Open the application in your browser. The **setup wizard** starts automatically on first launch:

1. Enter your **site name** and **base URL** (used for links in emails)
2. Create the **administrator account**
3. Optionally load **demo data** to start with a pre-configured navigation and sample content
4. Click **Complete setup** — you are redirected to the login page

### 4. Optional: SMTP Configuration

After login, go to **Admin → Site Configuration** to configure your SMTP server for email delivery.

### 5. Optional: MasBot chatbot

The chatbot widget `wChatBot` connects MyCMS2026 to **MasBot**, a separate AI chatbot service operated by the author at `masdrive.ch/masbot`. MasBot is **not part of this package**, and MyCMS2026 works fully without it — the widget only appears once it is configured.

**Access on request:** to use the widget you first need a MasBot account. Please ask via the [contact form](https://masdrive.ch/myprojects/contact.php); there is no entitlement to an account. MasBot runs with your **own API key** from an AI provider (Anthropic, OpenAI or xAI): store it in MasBot under **Mein Konto** and select **Eigener Schlüssel** for the bot. The AI usage is billed to your own provider account. The MasBot user interface is in German.

With an account:

1. Create a bot in MasBot and set up its knowledge base. Under **Einbinden → Zugangsschutz** enable protection and copy the bot ID and key; under **Allgemein → Weitere erlaubte Domains** add the domain of your MyCMS2026 instance.
2. Add the section below to `appsettings.Production.json` (create the file next to `appsettings.json` if it does not exist) and restart the application pool:

   ```json
   "MasBot": {
     "BaseUrl": "https://masdrive.ch/masbot/",
     "TokenHours": 8,
     "Bots": {
       "<bot-id>": "<key>"
     }
   }
   ```

3. In **Navigation**, add a page with the widget `wChatBot` and the bot ID as ConfigString. The page's read role controls who may use the chatbot.

The key never leaves your server; MyCMS2026 only passes a short-lived signed token to MasBot. Never commit `appsettings.Production.json` to a repository.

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

## Troubleshooting

### App_Data permissions

**Symptom:** On first launch the setup wizard does not appear. Instead you get one of these:

- `ERR_TOO_MANY_REDIRECTS` / "redirected you too many times" (older builds)
- a generic error page / HTTP 500 on `/Setup` (current builds)

**Cause:** The application pool identity cannot write to `App_Data/`. On first start MyCMS creates `App_Data/site.json`; if that fails, the request ends in an error. The Windows Event Log (*Application*, source *.NET Runtime*) then shows:

```
System.UnauthorizedAccessException: Access to the path '...\App_Data\site.json' is denied.
```

By default IIS grants the group `IIS_IUSRS` only **read** access to `C:\inetpub\wwwroot\...`. The app pool needs **Modify** on `App_Data/`.

**Fix (command line):** Open a command prompt **as Administrator** and run — replace the path and the app pool name with yours:

```
icacls "C:\inetpub\wwwroot\mycms2026\App_Data" /grant "IIS AppPool\MyCMS2026:(OI)(CI)M"
```

- `IIS AppPool\<name>` is the identity of the application pool (default identity *ApplicationPoolIdentity*). The name is shown in IIS Manager under **Application Pools**.
- `(OI)(CI)` applies the permission to all files and subfolders created later (e.g. `uploads/`, `pages/`).
- `M` = Modify (read, write, create, delete).

**Fix (Explorer):**

1. Right-click `App_Data` → **Properties** → **Security** → **Edit** → **Add**
2. Location: the local computer; enter `IIS AppPool\<your app pool name>` → **Check Names** → **OK**
   (the name is not found via *Advanced → Find*, it must be typed in)
3. Tick **Modify** under *Allow* → **OK**

If the app pool runs under a different identity (e.g. *NetworkService* or a domain account), grant Modify to that account instead.

**Verify:** Reload the site. The setup wizard should appear, and after completing it `App_Data/` contains `site.json`, `users.json` and `setup-complete`. No app pool restart is needed.

---

## License

[PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) — free for noncommercial use (personal, educational, nonprofit, government). Commercial use requires a separate license from the copyright holder.
