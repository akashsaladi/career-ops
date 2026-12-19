# career-ops desktop

Opens the career-ops dashboard in its own window, so nobody needs a terminal to use it. Double-click the icon, pick the person in the sidebar, and close the window when you're done.

The app does not carry its own copy of career-ops. It runs the checkout it was built from, so CVs, reports and the tracker stay in the same folders the CLI uses.

## What it does when it opens

1. Finds the career-ops folder (the one it was built from, or the one you picked under **Help → Change career-ops folder**).
2. Installs `web/` packages if they are missing, and rebuilds the site if `web/` changed since the last build. Only the first start after an update is slow (2-3 minutes).
3. Starts the site on a free local port (loopback only) and shows it.
4. Stops the site when you close the window.

Links to job postings and company pages open in your normal browser.

## Needs

- Windows 10 or 11
- Node.js 22 or newer on the PATH
- A career-ops checkout with `npm install` done once in its root (Playwright, for PDFs)
- For evaluations and tailoring: the same AI CLI you use with career-ops (Claude Code, Codex, ...), signed in

## Build the installer

```powershell
cd desktop
npm install
npm run dist
```

That writes `dist/career-ops Setup <version>.exe`. Running it installs for the current user and adds a desktop and Start menu shortcut. To try the app without installing, run `npm start`.

The installer isn't code-signed, so Windows SmartScreen will warn the first time. Choose **More info → Run anyway**.

## If something goes wrong

**Help → Open server log** shows what the site printed. The log lives in `%APPDATA%\career-ops-desktop\logs\server.log`.
