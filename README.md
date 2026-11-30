# JIGZ: THE ARTIST

Responsive, text-focused life simulation prototype with local browser saves.

## Files
- `index.html` — game
- `manifest.webmanifest` — installable app metadata
- `sw.js` — offline shell cache and update lifecycle
- `icon-192.png`, `icon-512.png` — app icons
- `.github/workflows/deploy.yml` — automatic GitHub Pages deployment

## GitHub Pages setup
1. Upload the contents of this folder to the root of the `jigz-the-artist` repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Push/commit to the `main` branch. The workflow publishes the site.
5. Open the Pages URL over HTTPS in Chrome on Android, then use Chrome's menu to install the app if offered.

## Save compatibility
The game continues to use the existing `jigz_artist_save_v1` localStorage key and version-1 save shape. Do not rename the key or change the save version without a migration plan.

## Important
Game saves remain in the browser on the device that created them. GitHub stores website source files, not player save data. Export backups from the Admin Panel regularly. Do not commit save backups or private data to this public repository.
