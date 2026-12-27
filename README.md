# CEYLON ODYSSEY — The Island Experience

A browser-first, mobile-friendly Sri Lankan tourism exploration game prototype.

## Current prototype
The first playable slice is planned around a stylized Negombo coastal village: local food, fishing village discovery, temple culture, waterfall lookout, tuk-tuk ride, and first-/third-person camera modes.

## Run locally
Serve the project over HTTP (rather than opening the HTML file directly):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## iPhone
Use Safari or Chrome rather than an embedded Facebook browser. WebGL and an internet connection are required for the current Babylon.js CDN-based prototype.

## GitHub Pages
1. Open Settings → Pages.
2. Under Build and deployment, choose **GitHub Actions**.
3. Push the game files to the `main` branch. The workflow in `.github/workflows/pages.yml` will publish the site.

## Important
The current prototype is procedural 3D geometry, not a photorealistic Unreal-quality game. Detailed licensed 3D assets, full-island terrain, vehicle physics, wildlife AI and richer experiences are future milestones.
