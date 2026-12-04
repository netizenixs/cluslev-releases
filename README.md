<p align="center">
  <a href="https://cluslev.com/app/"><img src="https://cluslev.com/logo.svg" width="72" alt="CLUSLEV"></a>
</p>

<h1 align="center">CLUSLEV</h1>

<p align="center">
  <strong>A fast local development environment for PHP &amp; Laravel on Windows.</strong><br>
  Every folder in <code>C:\cluslev\www</code> becomes <code>name.test</code>, with Nginx, PHP, MySQL/MariaDB,
  phpMyAdmin, Node.js and Composer one click away.
</p>

<p align="center">
  <a href="https://github.com/netizenixs/cluslev-releases/releases/latest"><strong>⬇ Download the latest version</strong></a>
  &nbsp;·&nbsp;
  <a href="https://cluslev.com/docs/">Documentation</a>
  &nbsp;·&nbsp;
  <a href="https://cluslev.com/app/">Website</a>
</p>

---

This repository holds the **downloads** for CLUSLEV: the Windows installer, the portable
zip and the files the app uses to update itself. The source code is not published here.

## Download

Open the [latest release](https://github.com/netizenixs/cluslev-releases/releases/latest)
and pick one of these files under **Assets**:

| File | What it is |
|---|---|
| `CLUSLEV_x.y.z_x64-setup.exe` | **Installer (recommended).** Installs for your Windows user, with no admin rights needed, and updates itself. |
| `CLUSLEV_x.y.z_x64_portable.zip` | **Portable.** Unzip to `C:\` and run `C:\cluslev\cluslev.exe`. Nothing is installed; delete the folder to remove it. |
| `latest.json`, `*.sig` | Used by the app's built-in updater. You don't need to download these. |

**Requirements:** Windows 10 or 11, 64-bit. CLUSLEV uses Microsoft Edge WebView2, which is
built into Windows 11; on Windows 10 the installer adds it if it's missing.

> **"Windows protected your PC"?** The installer isn't code-signed yet, so Microsoft
> SmartScreen may warn you the first time. Click **More info → Run anyway**. Updates are
> different: each one is signed, and CLUSLEV checks the signature before installing it.

## Getting started

1. Install and open CLUSLEV.
2. On the Dashboard, run **Quick setup**. It downloads PHP 8.4, Nginx, MariaDB, Redis,
   Composer and Node.js into `C:\cluslev\bin` (about 150 MB). Every download is checked
   against a SHA-256 checksum before it's installed.
3. Put a project in `C:\cluslev\www`, for example `C:\cluslev\www\shop`, and open
   `http://shop.test`. Laravel, WordPress, plain PHP, Node and static sites are detected
   automatically.

The first time CLUSLEV adds a `.test` domain, Windows asks for permission to edit the
hosts file.

Full guide: **[cluslev.com/docs](https://cluslev.com/docs/)**

## What's included

- **Projects & `.test` domains:** every folder in `www` is served at the same time by one Nginx.
- **Services:** Nginx, PHP (FastCGI worker pools), MySQL/MariaDB, PostgreSQL and Redis,
  started and stopped from the Dashboard or the notification-area icon.
- **Databases:** create, list and drop databases, plus phpMyAdmin. **Import** a `.sql`,
  `.sql.gz` or `.zip` file straight into a database: no size limit, and much faster than
  phpMyAdmin. MySQL runs with development settings (no binary log), so imports and writes
  are up to 10 times faster.
- **Backups:** save a database (or all of them) as a `.sql` file, and your configuration
  (settings, generated configs, SSL certificates, each project's `.env`) as a zip, from the
  Databases page, Settings or the notification-area menu. **Restore** puts a database
  backup back in one click.
- **Package Center:** download other versions of PHP, MariaDB, Nginx, Node.js, Composer,
  phpMyAdmin, Redis and PostgreSQL.
- **Terminal:** PowerShell with the active PHP, Composer, Node and database tools on `PATH`.
- **Logs:** everything CLUSLEV did, plus each service's own log.
- **AI assistants (MCP):** Claude, OpenAI Codex, Gemini, VS Code, Cursor, LM Studio and
  other AI tools can use CLUSLEV to see your projects, start services, create and back up
  databases, back up your configuration and read logs.
  [How to connect yours ↓](#use-it-with-your-ai-assistant)
- **Switching from another setup?** Import your existing projects and MySQL databases.
  CLUSLEV uses its own ports (web 8088/8443, MySQL 3307, PostgreSQL 5433, Redis 6380),
  so it can run next to your current setup while you move over.

Everything lives in one folder:

```text
C:\cluslev\
├── bin\    PHP, Nginx, MariaDB, Redis, PostgreSQL, Node.js, Composer
├── www\    your projects  →  name.test
├── data\   database files and CLUSLEV's own settings
├── etc\    generated configs and SSL certificates
├── logs\   service logs
└── backups\ database dumps and configuration backups (when you make them)
```

## Use it with your AI assistant

CLUSLEV speaks **MCP** (Model Context Protocol). Open **Settings → AI assistants** in
CLUSLEV, pick your AI app and click **Copy**: the line already has the right path to
`cluslev.exe`. For example, in Claude Code:

```powershell
claude mcp add --scope user cluslev -- "C:\cluslev\cluslev.exe" --mcp
```

Claude Desktop, Gemini CLI, Cursor, Windsurf, Cline, JetBrains AI and LM Studio (local
models) take this JSON in their MCP settings file. VS Code uses `"servers"` with
`"type": "stdio"`, and Codex CLI uses TOML. Settings shows the exact line for each, plus a
**Custom** option for any other MCP app.

```json
{ "mcpServers": { "cluslev": { "command": "C:\\cluslev\\cluslev.exe", "args": ["--mcp"] } } }
```

Then ask things like *"create a Laravel project called shop with a database"* or
*"why does shop.test show a 502?"*. The assistant can list projects, add a folder as
a project, start, stop or restart services, create databases, back up databases (to
`.sql` files) and its configuration (to a zip), fill in a project's `.env` database
settings, read logs and run quick version checks.

- Only programs on your computer can connect, and each request needs a random key.
- It can't run other commands or delete databases through CLUSLEV.
- One switch in Settings turns it off.

Details: [cluslev.com/docs/#ai](https://cluslev.com/docs/#ai)

## Free and Pro

CLUSLEV is **free to use**, including for commercial work. **Pro** adds:

- a different PHP version for each project
- more PHP workers, so many projects stay fast at once
- trusted HTTPS for `.test` sites
- PostgreSQL and Redis

Pro is **Rp 199.000, paid once**. It works forever on every version released in the
12 months after you buy it, on 2 computers, and keeps working offline for up to 14 days
between licence checks. [Get Pro →](https://cluslev.com/app/#pricing)

## Updates

The installed version tells you on the Dashboard when an update is ready. You can also
check yourself in **Settings → CLUSLEV home → Check for updates**. If you use the portable
zip, download the new zip and replace `cluslev.exe` with the new one.

## Uninstall

Remove **CLUSLEV** in **Windows Settings → Apps**. Your projects and databases in
`C:\cluslev` are **not** deleted. Back them up, then delete the folder yourself if you
no longer need them.

## Help and feedback

- Documentation and troubleshooting: [cluslev.com/docs](https://cluslev.com/docs/#troubleshooting)
- Found a bug or have an idea? [Open an issue](https://github.com/netizenixs/cluslev-releases/issues)
- Email: [hello@cluslev.com](mailto:hello@cluslev.com)

---

© 2026 Cluslev · [cluslev.com](https://cluslev.com)
