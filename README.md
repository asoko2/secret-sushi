# Secret Sushi: next round

A shared order pad for Secret Sushi Premium AYCE. Each person adds dishes from a photo menu on their own phone. You then read the combined round out to the waiter, and every round is kept in a history.

Static site (GitHub Pages) + Firebase Firestore for live sync. No build step.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app, menu data included |
| `img/` | Dish photos cropped from the menu PDF |
| `firebase-config.js` | Your Firebase web config (you fill this in) |
| `firestore.rules` | Security rules to paste into Firebase |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

## Setup (about 10 minutes)

### 1. Firebase
1. Go to https://console.firebase.google.com, choose **Add project**, give it any name, and turn Analytics off.
2. Go to **Build → Firestore Database → Create database**. Pick the location `asia-southeast2 (Jakarta)` and start in **production mode**.
3. On the **Rules** tab, replace everything with the contents of `firestore.rules`, then click **Publish**.
4. Open **Project settings** (the gear icon) and go to **Your apps**. Click the **Web** `</>` icon and register an app (Hosting isn't needed). Copy the `firebaseConfig` values into `firebase-config.js`.

The free Spark plan is plenty: 50k reads and 20k writes per day.

### 2. GitHub Pages
1. Push this folder to a GitHub repo.
2. In the repo, go to **Settings → Pages → Build and deployment**. Set Source to **Deploy from a branch**, pick `main` and `/ (root)`, and save.
3. After a minute the site is live at `https://<user>.github.io/<repo>/`.

### 3. Optional: lock the API key to your site
In Google Cloud Console, go to **APIs & Services → Credentials** and open the "Browser key" Firebase created. Under **Website restrictions**, add `https://<user>.github.io/*`.

## Using it
- When you open the site, it creates a table and adds `?t=<table id>` to the URL. Tap **Invite** to send that link to your friend, and both of you use the same link.
- Each person types their name once. Tap **+ Add** on dishes, and the counts sync live.
- The bottom bar opens **Read out**. Tap each line as you say it to the waiter. Then tap **Waiter has it → start round N** (tap twice to confirm).
- **Past rounds** has **+ Again** and **Repeat my part** for quick re-orders. Use **Start a new meal** on your next visit, or just open the bare site URL to get a fresh table.

## Security model
Anyone who has a table link can read and edit that table. Tables can't be listed, and table IDs are 10 random characters. The rules only allow the app's own collections and value shapes.
