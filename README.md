# Utang tracker for iPhone

A Home Screen web app. Your list is saved only on your phone and works offline.

## Put it online with GitHub Pages (free)
1. Sign in at github.com.
2. Click New repository. Name it `utang-tracker`, set it to Public, and click Create repository. Free GitHub Pages needs a public repository. Only the app's code is public; your list never leaves your phone.
3. On the new repository page, click "uploading an existing file". Drag in everything from this folder: index.html, manifest.webmanifest, sw.js, README.md and the icons folder. Click Commit changes.
4. Go to Settings, then Pages. Under Source pick "Deploy from a branch", choose `main` and `/ (root)`, then click Save.
5. After a minute or two, the app is at https://YOUR-USERNAME.github.io/utang-tracker/

## Install it on your iPhone
1. Open that address in Safari, not another browser.
2. Tap the Share button, then Add to Home Screen, then Add.
3. Open it from the new icon and start adding friends. Entries you add in Safari before installing stay in Safari.

## Keep your list safe
- Tap "Save a backup" now and then and pick Save to Files. Use "Restore a backup" on a new phone.
- Deleting the Home Screen icon also deletes the list on that phone.

## Updating the app later
Upload the changed files to the same repository, and change `VERSION` in sw.js (for example to `utang-v2`) so phones pick up the new version.
