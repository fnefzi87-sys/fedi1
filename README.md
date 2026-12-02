# nav — crew situation

A web app that tracks each crew member's situations (flying, duty rest, long leave, mission, ops duty, MAFFS duty, G BASA, P BASA, inspections, morning briefing), qualifications (IFR, TAC, medical check) and flight hours, with alerts 48 h and 24 h before each situation.

## Run it

It is a single static page: no build step, no server code.

- **GitHub Pages:** Settings → Pages → *Deploy from a branch* → `main` / `(root)` → Save. The app is then at `https://fnefzi87-sys.github.io/fedi1/`.
- **Locally:** open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to `http://localhost:8000`.

## iPhone / iPad (Safari)

1. Open the GitHub Pages address in Safari.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open nav from the home-screen icon. It runs full screen and works offline once opened.

## Where the data is kept

This version saves the data **on the device** (browser storage). Each phone has its own copy; it is not shared between crew members.

- Use **Dashboard → Data backup → Export backup** regularly to save a `.json` file.
- Use **Import backup** to restore it or move it to another device.
- On iPhone, the home-screen app and Safari keep separate data: use the home-screen app.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | Home-screen app settings |
| `sw.js` | Offline support |
| `icons/` | App icons |
