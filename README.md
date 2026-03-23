# Morning Briefing — GitHub Pages Setup

Hosts your morning briefing app at a free permanent URL you can bookmark on any device.

---

## Setup (~5 minutes)

### 1. Create a GitHub account (if you don't have one)
→ [github.com/signup](https://github.com/signup) — free, takes 2 minutes.

### 2. Create a new repository
1. Click **+** → **New repository**
2. Name it: `morning-briefing` (or anything you like)
3. Set it to **Public** ← required for free GitHub Pages
4. Click **Create repository**

### 3. Upload these 4 files
In your new repo, click **Add file** → **Upload files**, then drag and drop:
- `index.html`
- `manifest.json`
- `sw.js`

Click **Commit changes**.

### 4. Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Branch: `main` / folder: `/ (root)`
4. Click **Save**

GitHub will show you your URL — it'll look like:
```
https://YOUR-USERNAME.github.io/morning-briefing/
```

It takes ~1 minute to go live. That's your permanent bookmark URL.

---

## Bookmark it

**On desktop (Chrome/Safari/Firefox):**
- Visit your URL → bookmark it (Cmd+D) → drag to bookmarks bar

**On iPhone (Safari):**
- Visit your URL → tap Share → **Add to Home Screen**
- It'll appear as an app icon on your home screen

**On Android (Chrome):**
- Visit your URL → Chrome will show a banner: "Add to Home Screen"
- Tap it — it installs as a standalone app with no browser chrome

---

## That's it

Every morning: tap the icon, hit Generate, optionally hit Send to Gmail. ~30 seconds.

The app uses your active Claude.ai session for the API — no separate billing required.
