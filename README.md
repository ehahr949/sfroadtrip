# SF Family Road Trip

A private, mobile-friendly trip companion for our July 2026 San Francisco road trip — itinerary, maps, trivia, car games, and a spinner. Locked behind a family PIN.

**PIN: `6791`** (change it anytime — see below)

---

## Host it on GitHub Pages (about 5 minutes)

You only need the files in this folder: `index.html`, `.nojekyll`, and this `README.md`.

### Option A — all in the browser (easiest, no tools)

1. Go to **https://github.com** and sign in (create a free account if needed).
2. Click the **+** (top right) → **New repository**.
3. Name it something like `sf-road-trip`. Set it to **Private** if you like — Pages still works, but note the published site itself is public either way (see "About the PIN" below). Click **Create repository**.
4. On the new repo page, click **uploading an existing file** (or **Add file → Upload files**).
5. Drag in **`index.html`** and **`.nojekyll`** (and optionally this README). Click **Commit changes**.
6. Go to **Settings → Pages** (left sidebar).
7. Under **Build and deployment → Source**, choose **Deploy from a branch**. Set branch to **`main`** and folder to **`/ (root)`**. Click **Save**.
8. Wait ~1 minute, then refresh. GitHub shows your live link at the top of the Pages screen, like:
   `https://YOUR-USERNAME.github.io/sf-road-trip/`
9. Open it on your phone, enter **6791**, and add it to your Home Screen (Share → Add to Home Screen).

Send the same link + PIN to Tavvy and she does the same.

### Option B — with git on your computer

```bash
# in this folder
git init
git add index.html .nojekyll README.md
git commit -m "SF road trip app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/sf-road-trip.git
git push -u origin main
```
Then do steps 6–9 above (Settings → Pages).

---

## Notes

### About the PIN
The PIN (`6791`) keeps casual visitors out — it's a simple gate, **not real security**. GitHub Pages serves the files publicly, so anyone who opens the page's source could find the PIN or skip past it. That's fine for "keep it in the family," but don't put anything truly sensitive in here. For real privacy you'd need a host with actual login.

### Check-offs save per device
On a normal website there's no live sync between phones, so each phone saves its **own** check-offs, notes, plate hunt, and trivia scores (stored in that browser). They persist across visits on that device. If you ever want true cross-phone sync, that needs a small backend — ask and it can be added.

### Change the PIN
Open `index.html`, find this line near the scripts:
```
const LOCK_PIN='6791';
```
Change `6791` to whatever you want, re-upload the file, done.

### "Lock app" button
At the very bottom of the app there's a **🔒 Lock app** button — tap it to clear the unlock on that device and require the PIN again (handy for testing).
