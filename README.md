# A little birthday sky for Titas ♡

This project contains two versions of the same birthday page and the assets they need.

## Files
- `index.html` — final, view-only birthday website.
- `editable-master.html` — editable version with text editing, photo replacement, local text saving, and a **Download updated page** button.
- `assets/` — the three supplied photos and the supplied MP3. No chibi illustrations are included.

## Edit and preserve changes
1. Open `editable-master.html` in a browser.
2. Click **Edit this page**, then click any outlined text to edit it. Click **Finish editing** when done.
3. Click a gallery frame to choose a replacement photo.
4. Click **Download updated page** to download an HTML copy containing your current text and photo previews. Keep it in the project folder beside `assets/`. The button also saves text in that browser, but local browser storage alone does not travel to another device.
5. If you replace the audio, put the new file in `assets/` and update the `src` on the `<audio id="bgMusic">` element.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `titas-birthday`).
2. Upload `index.html` and the entire `assets` folder. You may also upload `editable-master.html` if you want to keep it in the repository; it is not required for the public site.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.
6. Test the published URL on a phone or another device. Keep the `assets` folder alongside `index.html`; the relative paths depend on it.

## Music note
Music does not autoplay. The visitor must tap the music button to start it. The supplied MP3 is included as `assets/love-maybe.mp3`. Only publish audio you have permission to share.

## Quick checks
All image/audio references in `index.html` and `editable-master.html` are relative paths inside this project. The page is self-contained apart from its Google Fonts import (it falls back to system fonts if those fonts cannot load).
