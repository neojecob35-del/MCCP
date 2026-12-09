# Campaign Radar — Deploy + APK Guide

Walang binago sa `G:\apps\auto update`. Ito ay **hiwalay na kopya** na
ready i-push sa GitHub, i-deploy sa Render, at i-package sa Android APK gamit
ang PWABuilder.

---

## Ano ang nasa folder na ito

| File | Purpose |
|---|---|
| `server.js` | Server + scraper. Binds to `0.0.0.0` and uses Render's `PORT`. |
| `index.html` | Dashboard (may PWA tags + service-worker registration na). |
| `manifest.webmanifest` | PWA manifest (name, icons, standalone display). |
| `sw.js` | App-shell service worker (offline fallback; `/api/*` is never cached). |
| `offline.html` | Screens kapag walang internet. |
| `icons/` | 192/512 + maskable icons, Apple touch icon, favicon. |
| `render.yaml` | Render Blueprint (Node, free plan, `/health` check). |
| `assetlinks.example.json` | Template para mawala ang address bar sa APK. |
| `package.json` | `npm start` → `node server.js`. |
| `preview.html` | Offline snapshot ng board (naka-bake ang huling data). |

> Ang hindi lang kasama sa kopya: `preview.png`, `.claude/`, `.cr-session.json`,
> at `*.bak` (local editor/backup files).

---

## 1) Test muna locally (optional)

```bat
cd /d "G:\apps\Apk"
node server.js
```

Open <http://127.0.0.1:4173>. Check din <http://127.0.0.1:4173/health>.

Kung gusto mong private sa PC lang: `set HOST=127.0.0.1` bago mag-`node server.js`.

---

## 2) I-push sa GitHub

Gumawa ng **bagong empty repo** sa github.com (walang README, walang .gitignore).

**Kung may Git for Windows:**

```bat
cd /d "G:\apps\Apk"
git init
git add .
git commit -m "Campaign Radar PWA - Render ready"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/campaign-radar.git
git push -u origin main
```

**Kung walang Git (web upload):** sa bagong repo → **Add file** →
**Upload files** → i-drag ang lahat ng laman ng `G:\apps\Apk` (walang
`node_modules`) → **Commit changes**.

---

## 3) Deploy sa Render

### Option A — Blueprint (recommended)

1. Render Dashboard → **New +** → **Blueprint**.
2. Connect ang GitHub repo.
3. Makikita ang `render.yaml` → **Apply**.
4. Hintayin ang deploy, tapos buksan ang URL:
   `https://campaign-radar-xxxx.onrender.com`

### Option B — Manual Web Service

1. **New +** → **Web Service** → connect repo.
2. Settings:
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/health`
   - **Instance Type:** Free
3. **Create Web Service**.

Notes:
- `PORT` ay automatic na binibigay ng Render; `HOST` defaults to `0.0.0.0`.
- Free plan: natutulog after ~15 min idle → first open can take 30–60s.
  Optional: gumawa ng free UptimeRobot monitor sa `/health` every 10 min.

---

## 4) Gawing Android APK (PWABuilder)

1. Buksan <https://www.pwabuilder.com>.
2. I-paste ang Render URL → **Start**.
3. Check ang report: dapat may **Manifest**, **Service Worker**, at **HTTPS**.
4. **Package for stores** → **Android** → **Download**.
5. Makukuha mo ang:
   - `.apk` — direct install sa phone
   - `.aab` — para sa Play Store
   - `assetlinks.json` — para walang address bar
6. I-transfer ang `.apk` sa phone → i-install (allow "Install unknown apps").

### Para mawala ang address bar (TWA)

1. Sa PWABuilder output, hanapin ang **SHA-256 fingerprint** at `package_name`.
2. Kopyahin ang `assetlinks.example.json` → gawing `assetlinks.json` sa root
   ng repo, palitan ang package name at fingerprint.
3. Commit + push (auto-deploy ang Render).
4. I-verify: `https://YOUR-APP.onrender.com/.well-known/assetlinks.json`
   dapat may JSON na lumabas.
5. I-uninstall at i-install ulit ang APK.

---

## 5) Troubleshooting

| Problem | Fix |
|---|---|
| Walang campaigns / banner error | Tingnan ang `/health` (`lastError`). Baka na-block ng Cloudflare ang Render IP. Subukan i-set ang env var `DISCOVER_API=0` sa Render at redeploy. |
| Unang open sobrang tagal | Free plan cold start. Mag-antay o gumamit ng uptime ping. |
| Lumang UI pagkatapos ng update | I-bump ang `VERSION` sa `sw.js` (e.g. `campaign-radar-v2`) tapos redeploy. |
| APK may address bar | Hindi pa naka-host ang `assetlinks.json`, o mali ang fingerprint/package name. |
| Social profile thumbnails missing | Server-side fetch ng Instagram/TikTok; puwedeng rate-limited ang Render IP. |
| AI assistant | Ang `/api/assistant` ay naka-point sa local AI (`127.0.0.1:10100`) — hindi ito gagana sa Render unless mag-set ka ng `AI_BASE_URL` at `AI_API_KEY`. |

---

## 6) Redeploy

Automatic ang deploy sa bawat `git push` sa `main`. Manual: Render Dashboard →
service → **Manual Deploy** → **Deploy latest commit**.

---

## Local Windows extras (kasama pa rin)

- `start.bat` — double-click launcher
- `watch-server.js` — auto-restart watchdog
- `install-autostart.bat` — start sa Windows sign-in

Hindi kailangan ang mga ito sa Render; nasa repo lang para sa local use.
