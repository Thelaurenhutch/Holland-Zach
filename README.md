# Holland & Zach Shower — Setup

Four files, one Firebase project, no server:

- `index.html` — the guest invite. Meet link, guest photo album + slideshow, and a link into the game.
- `game.html` — the game itself, opened from a link on the invite. Guests play here.
- `results.html` — **your** page. Drives the game and shows the full results. Don't share this link.
- `firebase-config.js` — the Firebase project settings, shared by all three pages above.

## 1. Firebase (free)
1. console.firebase.google.com → **Add project** → name it, skip Analytics.
2. Left menu → **Build → Realtime Database** → **Create Database** → start in **test mode**.
3. Project settings (gear icon) → scroll to **Your apps** → **Web app** (`</>` icon) → register, no hosting needed.
4. Copy the `firebaseConfig` object it gives you.
5. Paste it into `firebase-config.js`, replacing the placeholder block. That one file feeds all three pages — you only edit it once.

Firebase's web config (the `apiKey`, `databaseURL`, etc.) isn't a private secret — it's a public project identifier, safe to have in a public repo. It's kept in its own file here just to keep it out of the way, not because it needs to be hidden. **What actually needs locking down is the Realtime Database rules.** Test-mode rules (`read`/`write: true` for anyone) expire automatically after 30 days, which is fine to launch with for a one-time event — but if you'd rather not leave the database wide open the whole time your repo is public, go to **Realtime Database → Rules** in the Firebase console and use something like:

```json
{
  "rules": {
    "config": { ".read": true, ".write": false },
    "votes": { ".read": true, ".write": true },
    "game":  { ".read": true, ".write": true },
    "photos":    { ".read": true, ".write": true },
    "photoFull": { ".read": true, ".write": true },
    "recipes":     { ".read": true, ".write": true },
    "recipeFull":  { ".read": true, ".write": true }
  }
}
```

This is still open to anyone with the database URL (there's no login system here), but it at least scopes writes to only the paths this app actually uses, instead of the whole database. If you want it locked down completely after the event, set `.read`/`.write` to `false`.

Photos are stored in the Realtime Database itself (shrunk in the browser first, ~200–500KB each), so there's nothing extra to enable — no Cloud Storage, no billing card. The free tier is 1 GB stored / 10 GB downloaded per month, which is far more than a shower's worth of photos.

## 2. Edit before publishing
- The Google Meet link is **not** stored in this file/repo — it's kept private in Firebase so it doesn't end up public on GitHub. In the Firebase console, go to **Realtime Database → Data** and add:
  ```json
  { "config": { "meetLink": "https://meet.google.com/xxx-xxxx-xxx" } }
  ```
  (Click the `+` next to your database root, add a node named `config`, then inside it a node named `meetLink` with your real link as the value.) The page fetches this at runtime and fills in the **Join the Google Meet** button.
- `index.html`: replace the date/time line (`Sunday · 9.13.26 · 3:00 PM Eastern`).
- `game.html` and `results.html`: adjust the `questions` array if you want to tweak any prompts (must match exactly between the two, same order).

## 3. GitHub Pages
1. New repo (e.g. `holland-zach-shower`), public.
2. Upload `index.html`, `game.html`, `results.html`, and `firebase-config.js` to the repo root.
3. Repo → **Settings → Pages** → Source: `main` branch, `/root` → Save.
4. Guest link: `https://yourusername.github.io/holland-zach-shower/`
5. Your host screen: `.../results.html`

## 4. Running the game on the day

Everyone answers the same question at the same time. Guests can't skip ahead — their phones follow whatever you're showing.

Guests reach the game by tapping **Open the game →** on the invite (`index.html`), which takes them to `game.html`. Until you start it, that page shows a greyed-out preview with a "waiting for the host to start" badge, so there's nothing to tap yet.

1. Open `results.html` on the computer you're screen-sharing. It starts in **Lobby**.
2. When everyone's on the call, hit **Start the game**. Question 1 appears on every guest's phone at once.
3. Guests tap Holland or Zach. Your screen counts votes coming in (it doesn't show *which* way until you say so). Guests can change their pick until you reveal.
4. Hit **Reveal answers** — the split and everyone's name appear on your screen *and* on their phones.
5. **Next question →** moves everyone on. **← Back** revisits one.
6. After the last question, **Finish** shows the wrap-up. Every question stays revealed in the list below for scrolling through.

Keyboard shortcuts while screen-sharing: **→** next, **←** back, **space** reveal.

Other buttons:
- **Show unrevealed** — peek at questions you haven't revealed yet. Only do this when you're *not* screen-sharing; it spoils them.
- **Reset everything** — wipes all votes and returns to the lobby. Good for a test run beforehand. Photos are untouched.

## 5. Names on votes

The first time a guest votes or adds a photo, they're asked for their name (stored on their device, so only once — it carries over between the invite and the game since both live on the same site). Names show up next to every vote on the reveal, and under each photo. If someone typos their name they can tap **not you?** near the top of either page to fix it — their existing votes get relabelled automatically.

## 6. Photo album

Guests tap **+ Add photos** on the invite page and can pick several at once. Photos are resized in their browser before uploading, so even big phone photos go through fine on cell data.

Everything lands in a slideshow at the top of the album section — it auto-advances every 5 seconds, and there are arrows, swipe, a pause button, and a **Full screen** button if you want to project it during the call. Tapping the big photo opens it larger. Thumbnails below jump to any photo.

A guest can remove a photo they added themselves — a **Remove** button appears next to the slideshow controls whenever the photo currently showing is one they uploaded (matched to their device, not their typed name, so it can't be spoofed by someone else using the same name). It's gone for everyone once removed.

Nobody else can remove someone else's photo from the page itself. If you (Holland & Zach) need to take down a photo someone else posted, go to Firebase console → Realtime Database and delete the matching entry under both `photos` and `photoFull`.

## 7. Recipe book

Below the photo album, guests can add a favorite recipe — typed text, a photo of a recipe card, or both. Every submission becomes a page in one shared book that guests flip through (arrows, swipe, or a click) on `index.html`. Same rules as photos: a guest can remove a recipe they added themselves (matched to their device), and Holland & Zach can delete anyone's by going to Firebase console → Realtime Database and removing the entry under both `recipes` and `recipeFull`.

## Testing before the day

Open the invite on your phone and `results.html` on your computer, tap through to `game.html`, play through a couple of questions, add a photo, then hit **Reset everything**. Guest devices remember their name and nothing else, so a reset gives you a clean slate.
