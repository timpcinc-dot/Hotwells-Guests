# 315 Hotwell Road — Guest Guide (web app)

This folder is a complete, self-contained website. Put these files in a GitHub
repository, switch on GitHub Pages, and you get a public link you can share with
guests (or turn into a QR code). It works on any phone in a normal browser, and
it also works even if a phone opens it without JavaScript.

## What's in this folder

- `index.html` — the guest guide itself (this is the home page)
- `manifest.webmanifest` — lets phones "install" it like an app
- `icon-192.png`, `icon-512.png` — the app icon
- `.nojekyll` — tells GitHub to serve the files as-is
- `README.md` — this file

> Keep all of these files together, in the same folder, with these exact names.

## Publish it on GitHub Pages (no coding needed)

1. Go to https://github.com and sign in (create a free account if you don't have one).
2. Click the **+** at the top right → **New repository**.
3. Give it a name, e.g. `hotwell-guest-guide`. Set it to **Public**. Click **Create repository**.
4. On the new repo page, click **uploading an existing file** (the link in the
   "Quick setup" box). Then drag **all the files from this folder** into the
   upload area — including the `.nojekyll` file. Click **Commit changes**.
5. In the repo, go to **Settings** (top menu) → **Pages** (left menu).
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
   Set **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
7. Wait 1–2 minutes, then refresh the Pages settings screen. It will show a link
   like:

   `https://YOUR-USERNAME.github.io/hotwell-guest-guide/`

   That's your live guide. Open it on your phone — the dropdowns and the
   Your Stay / The Neighbourhood buttons will all work.

## Share it with guests

- Copy the link above into your booking-platform messages, or
- Make a free QR code (e.g. search "QR code generator", paste the link) and pop
  it on the fridge or in a welcome note.

## Make it feel like an app (Add to Home Screen)

On the live link in **Safari (iPhone)**: tap the **Share** icon → **Add to Home
Screen**. On **Chrome (Android)**: tap the **⋮** menu → **Add to Home screen**.
It will appear with the brass "315" icon and open full-screen, no browser bars.

## Updating the guide later

When you want to change wording, re-upload the new `index.html`:
GitHub repo → click `index.html` → the **pencil (Edit)** icon, or use
**Add file → Upload files** and drop the new version in, then **Commit changes**.
The live link updates within a minute (you may need to fully refresh the page).

## Adding the Tenants guide too (optional)

If you also want the tenants guide online, add its file to the same repo (give it
a simple name like `tenants.html`). It will be reachable at
`https://YOUR-USERNAME.github.io/hotwell-guest-guide/tenants.html`.
Tell me if you'd like me to prepare that file the same way.
