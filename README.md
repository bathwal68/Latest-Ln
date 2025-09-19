# Deploy LabourNet Housing Onboarding (Free, OneDrive-only)

This is a static, offline-first web app. You can host it for free and use a shared JSON file on OneDrive as the source of truth—no servers or databases required.

Quick options:
- Static hosting: GitHub Pages or Cloudflare Pages (free)
- Shared data: OneDrive shared JSON (read-only pull) + optional Microsoft sign-in to write back

## 1) Host static site for free

Files to host:
- `index.html`, `service-worker.js`, `sample_data.json`
- `assets/` (logo files, manifest, and OneDrive config/scripts)

Recommended hosts (both 100% free for this size):

### Option A: GitHub Pages
1. Create a GitHub repo and push these files at the repo root.
2. In GitHub → Settings → Pages → Build and deployment: set Source = Deploy from a branch, Branch = main, Folder = / (root).
3. Wait a minute; your site will be served at https://<user>.github.io/<repo>/

Tip: If you serve from a subpath, `index.html` uses relative URLs so it works fine.

### Option B: Cloudflare Pages
1. Create a new Pages project → Connect to your GitHub repo.
2. Build command: none (static).
3. Output folder: `/` (root). Deploy.

The site is a PWA and works offline thanks to `service-worker.js`.

## 2) Use OneDrive shared JSON (no backend)

This option keeps the app static and free, while letting everyone read the same shared dataset from a single JSON file. You can also optionally write back to that file after signing in with Microsoft.

Read-only shared file (simplest):
1. Create a JSON file in OneDrive (for example, `/Documents/housing_data.json`). Start by exporting JSON from the app or copy `sample_data.json`.
2. In OneDrive, share the file with “Anyone with the link” and copy the sharing link.
3. Open the app → Settings → Remote Data (HTTP/OneDrive link).
4. Paste the sharing link into “Remote JSON URL”.
5. Optionally tick “Auto-load on startup” so the app fetches the shared data each time it opens.
6. Click “Load from remote now” to pull the data into the app.

Notes on read-only:
- Some OneDrive links may block cross-origin requests (CORS). If the “Load from remote now” fails with CORS, alternatives that work well: GitHub Gist raw URL, GitHub Pages, or Cloudflare R2/bucket with public read.
- The app expects the URL to return a JSON array of requests. Use the app’s “Export JSON” button to generate compatible content.

Optional: write back to OneDrive (push JSON on Save)
1) Register a Microsoft app (free)
- Go to https://entra.microsoft.com → Azure Active Directory → App registrations → New registration.
- Supported account types: “Accounts in any organizational directory and personal Microsoft accounts (common)”.
- Add a Web redirect URI: `https://YOUR_SITE_ORIGIN/` (for example, your GitHub Pages origin). Save.
- API permissions → Add a permission → Microsoft Graph → Delegated → Files.ReadWrite. Grant admin consent if needed for work tenants; for personal accounts it’s immediate.

2) Configure the app in code
- Edit `assets/onedrive-config.js` and set:
  - `clientId`: your Azure app’s Application (client) ID
  - `redirectUri`: your site origin (must exactly match the app registration)
  - `scopes`: `Files.ReadWrite offline_access` (already defaulted)
- Deploy this file along with the app.

3) Connect and save
- Open the app → Settings → OneDrive Write-back.
- Click “Connect Microsoft” and sign in. Status should show “Connected”.
- Set “OneDrive File Path” to where you want to keep data, e.g., `/Documents/housing_data.json`.
- Click “Save to OneDrive now” to push the full dataset JSON.
- Enable “Auto-save to OneDrive” to push on every Save in the drawer.

Tips:
- Instead of a path, you can also paste a OneDrive sharing link into the “OneDrive File Path”. The app will write via Microsoft Graph to that shared item.
- If multiple editors save concurrently, the last writer wins.

## 3) Windows PowerShell quick publish

If you’re not using Git yet and just want to zip and upload to a static host:

1. Open Windows PowerShell in the project folder.
2. Create a zip:
```powershell
Compress-Archive -Path * -DestinationPath site.zip -Force
```
3. Upload `site.zip` to your static host of choice and unpack.

## Troubleshooting
- Remote JSON load fails: likely CORS. Host the JSON on a public URL that allows cross-origin fetch (GitHub Pages/Gist/Cloudflare Pages) or use a OneDrive link type that permits cross-origin access.
- OneDrive write fails: ensure you connected Microsoft in Settings, the app has Files.ReadWrite permission, and the path or sharing link is correct.
- Service worker cache: after deploying changes, hard refresh (Ctrl+F5) once to pick up the latest assets.

## Next ideas
- Add conflict resolution UX if two users edit the same request simultaneously (currently last-writer-wins).
