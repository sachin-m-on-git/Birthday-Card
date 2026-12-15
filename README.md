# Happy Birthday, Arun Kumar

An animated 3D birthday card: a swaying, draggable cake, a hand-sprinkled chocolate doughnut, wishes, confetti and a birthday tune.
Made by Sachin M.

## Publish on GitHub Pages

1. Create a new repository on GitHub (for example `arun-birthday`).
2. Upload everything in this folder, keeping the structure: `index.html`, `assets/`, `.nojekyll`.
3. Open **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Run it locally

The 3D models are loaded as separate files, so opening `index.html` by double-click will not work. Use a small local server:

    python -m http.server 8000

Then open http://localhost:8000.

## Structure

- `index.html` – the whole page (HTML, CSS, JS)
- `assets/models/` – `cake.glb`, `doughnut.glb`
- `assets/js/` – three.js r147 with GLTFLoader and RoomEnvironment (MIT licence in `THREE-LICENSE.txt`)

Fonts (Bagel Fat One, DM Sans) load from Google Fonts. Music autoplay starts on the first tap, because browsers block sound before any interaction.
