# Feelings Wheel — PWA

An installable web-app version of Dr. Gloria Willcox's Feeling Wheel
(via The Gottman Institute): 6 core emotions × 6 secondary feelings × 1
tertiary feeling each = 78 distinct feelings to choose from.

Entries are stored privately in the user's own browser. No server, no
account, no data collection.

---

## Files in this folder

- `index.html` — the entire app (HTML/CSS/JS in one file)
- `manifest.json` — PWA manifest (icon, name, install behavior)
- `service-worker.js` — caches the app for offline use
- `icon-192.png`, `icon-512.png`, `icon-apple.png`, `icon-maskable-512.png` — app icons

No build step. Don't edit anything; just upload the folder.

---

## Deploy via GitHub Pages from your iPad

You can do all of this in Safari on iPad. No computer needed.

### 1. Get the files onto your iPad

If you have the zip file from Claude:
- Tap to download
- In the Files app, long-press the zip and choose "Uncompress"
- You'll have a folder with all the files

### 2. Create a GitHub account (if you don't have one)

- In Safari, go to **github.com**
- Tap **Sign up** in the top-right
- Use any email — free tier is fine

### 3. Create a new repository

- After login, tap the **+** icon in the top-right corner → **New repository**
- Repository name: **`feelings-wheel`** (or whatever you like — affects the URL)
- Make it **Public** (required for free GitHub Pages)
- Check **"Add a README file"**
- Tap **Create repository**

### 4. Upload the files

- On the new repo page, look for **"Add file"** → tap **"Upload files"**
- Tap the upload area. Safari will offer "Photo Library", "Take Photo", or **"Choose Files"** — tap **Choose Files**
- Navigate to your unzipped `feelings-wheel` folder in Files
- Select **all of these files at once** (long-press one, then tap each):
  - `index.html`
  - `manifest.json`
  - `service-worker.js`
  - `icon-192.png`
  - `icon-512.png`
  - `icon-apple.png`
  - `icon-maskable-512.png`
- Tap **Open** to upload
- Scroll down and tap **"Commit changes"**

> Note: don't upload them inside a subfolder. They need to be at the
> root of the repo. If GitHub puts them in a folder, drag them out.

### 5. Turn on GitHub Pages

- In your repo, tap the **Settings** tab (might be hidden in a "…" menu on iPad)
- In the left sidebar, tap **Pages**
- Under "Build and deployment":
  - **Source**: choose **"Deploy from a branch"**
  - **Branch**: choose **`main`** and folder **`/ (root)`**
  - Tap **Save**
- GitHub will show a yellow banner saying it's deploying. Wait about a minute.
- Refresh the page. You should see a green message with your URL:
  `https://YOUR-USERNAME.github.io/feelings-wheel/`

### 6. Share the link

That URL is now public. Anyone you share it with can:
- Open it in their phone's browser
- Tap **Share → Add to Home Screen** (iPhone) or **Install app** (Android Chrome) to make it feel like a real app
- Their entries are stored privately in their own browser

---

## Updating the app later

If you ever want to change something (add a feeling, tweak colors):

1. In the GitHub repo, tap `index.html` → tap the pencil icon to edit
2. Make changes, then **Commit changes**
3. **Important:** also bump the `CACHE_VERSION` string in `service-worker.js`
   (e.g. `v4` → `v5`), or returning users will still get the cached old version.

GitHub Pages redeploys automatically after every commit.

---

## How users install it

**iPhone / iPad (Safari):**
1. Open your URL in Safari
2. Tap the Share button (square with ↑)
3. Scroll and tap "Add to Home Screen"
4. Tap Add — now it lives on the home screen like a real app
   (full-screen, no browser chrome, colorful wheel icon)

**Android (Chrome):**
- Chrome usually prompts "Add to Home screen" automatically
- Or use ⋮ menu → "Install app"

**Desktop (Chrome / Edge):**
- Look for the install icon (⊕) in the address bar
- Or ⋮ menu → "Install Feelings Wheel"

After install, the app works fully offline.

---

## Exporting the journal

In the Journal tab, the **Export** button:
- On phones with iOS share sheet support: opens the share menu → tap **Notes** to save into Apple Notes
- Otherwise: copies a formatted plain-text journal to the clipboard

---

## Privacy

Because everything is stored in the user's own browser, each person has
their own private journal on their own device. You will not see your
friend's entries; they won't see yours. There is no shared database.

If a user clears their browser data or uninstalls the home-screen app,
their entries are lost. The Export button is the backup mechanism.

If shared/synced journaling becomes important later, the next step would
be adding a backend (Supabase, Firebase) — but that requires user
accounts and a deployed server.

---

## Customizing (optional)

To change feelings, edit the `FEELINGS` array near the top of the
`<script>` block in `index.html`. Each emotion has:
- `label` — the core feeling name (displayed in the inner ring)
- `colors` — three shades: `[core, secondary ring, tertiary ring]`
- `textDark` — the dark variant used for labels and selected-state strokes
- `secondary` — an array of 6 secondary feelings; each has a `label` and
  a single-element `tertiary` array

Look and feel (fonts, gradients, layout) lives in the `<style>` block.
Don't forget to bump `CACHE_VERSION` whenever you redeploy.
