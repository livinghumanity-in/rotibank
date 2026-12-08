# Roti Bank on GitHub Pages – version 14

## 1. Apps Script first (2 minutes)
1. Paste the new **Code.gs** and **Index.html** into Apps Script → Save.
2. Deploy → Manage deployments → ✏️ → Version: **New version** → Deploy.
   (Who has access must stay **Anyone**.)
3. Copy the **Web app URL** (ends with /exec).
The old link keeps working exactly as before.

## 2. Put the Web app URL into config.js
Open **config.js** in Notepad, replace PASTE_YOUR_WEB_APP_URL_HERE with the URL (keep the quotes), save.

## 3. Upload to GitHub
1. Log in as **livinghumanity-in** → open the **rotibank** repository.
2. **Add file → Upload files** → drag in: index.html, config.js, manifest.json, sw.js,
   icon-192.png, icon-512.png, icon-maskable-512.png (README.md optional) → **Commit changes**.
3. Settings → Pages must say: Deploy from a branch → main → / (root).
4. Wait 1–2 minutes, then open **https://livinghumanity-in.github.io/rotibank/**

## 4. Test before telling volunteers
- Log in, open Register, Food, People, save something small, check the Sheet.
- Tap ↻ at the top right → "Refreshed ✓".
- In Chrome: "Install The Roti Bank App" (or ⋮ → Install app) → it appears on the home screen, no Google ribbon.

## Later updates
- A change to the page = upload the new index.html (and sw.js, whose version name changes each time).
- A change to the server = paste Code.gs and deploy a new version, as always.
- config.js only changes if the Web app URL ever changes.
