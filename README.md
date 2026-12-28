# Paddle Pop

A tiny, self-contained brick-breaker game in a single HTML file.

## Play

- **Online:** https://jwal2417-byte.github.io/paddle-pop/index.html
- **Locally:** open `paddle-pop.html` in any browser — no build step, no dependencies.

## Install

This is a Progressive Web App (PWA). On most phones and desktops you can:

- **Chrome / Edge / Android:** tap the **Install** icon in the address bar
- **Safari on iOS:** tap **Share → Add to Home Screen**
- **Firefox:** menu → **Install**

Once installed, it runs offline without a browser frame.

## Controls

- Move the paddle with your mouse, finger, or the ← → keys
- Press Space or click **Play** to start
- Each bounce scores a point; the ball speeds up as you go
- Hit the ball with the paddle's edge to angle it more steeply
- Your best score is saved in the browser

## Project files

| File | Purpose |
|------|---------|
| `index.html` | Main game page + service-worker registration |
| `paddle-pop.html` | Original standalone game file |
| `manifest.webmanifest` | PWA metadata, icons, install prompt info |
| `service-worker.js` | Caches assets so the game works offline |
| `icons/` | App icons and install screenshot |

## License

MIT
