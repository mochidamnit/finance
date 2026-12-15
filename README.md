# Finance (personal iPhone app)

A personal budget app that installs on your iPhone home screen. You log daily spending, see each month, and track savings funds, payday transfers and trips.

**Your data never leaves your phone.** This repository only holds the empty app. Everything you enter is saved in the app's storage on your iPhone.

## 1. Put the app online (once, about 5 minutes)

1. On a computer, go to github.com and sign in.
2. Click **+** (top right) → **New repository**.
3. Name it `finance`. Choose **Public**. Free GitHub Pages needs a public repo, and that's fine because the repo only holds code. Click **Create repository**.
4. On the new repo page, click **uploading an existing file**.
5. Drag in everything from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder.
   - **Do not upload `starting-data.json`.** It holds your figures and stays private.
6. Click **Commit changes**.
7. Go to **Settings** → **Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, **Branch** to `main`, folder `/ (root)`. Click **Save**.
8. Wait a minute or two, then refresh the page. It shows your link, something like `https://YOUR-USERNAME.github.io/finance/`.

## 2. Install it on your iPhone

1. Open that link in **Safari** (it has to be Safari).
2. Tap the **Share** button → **Add to Home Screen** → **Add**.
3. Open **Finance** from your home screen. It runs full screen and works offline.

## 3. Load your starting figures (once)

1. Save `starting-data.json` to your iPhone's **Files** app (AirDrop it, or save it from email or iCloud Drive).
2. In the app, go to **Setup** → **Backup** → **Restore from backup file**, then pick `starting-data.json`.

That loads your salary, bills, budgets, accounts, savings funds, the 2027 target and your travel budget.

## Backups

- iPhone can occasionally clear web-app storage, so the app reminds you **weekly** to save a backup.
- Tap **Back up** and save the file to iCloud Drive or Files.
- To move to a new phone, install the app there and restore your latest backup.
- **Export expenses as CSV** gives a file you can paste into the "2027 Finance Tracker" Sheet as a backup.

## Updating the app later

Replace `index.html` (or any file) in the GitHub repo with a new version. Your phone picks it up the next time you open the app with internet. Opening it twice may be needed. Your data is not affected.

## How it handles years

- The app always uses today's date. Months and years follow automatically.
- On 1 January, it carries your categories, funds and balances over and asks for the new year's savings target.
- Budget changes take effect from the month you choose, so earlier months keep their old amounts.
