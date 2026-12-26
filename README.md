# Guptaji Cafe (G+2) — Interactive 3D Coordination Model v2.5

Open the interactive 3D model directly in any phone or desktop browser:

**Live Link:** https://0mpardeshi.github.io/guptaji-cafe-3d/

## What's included
- `index.html` — Single-page interactive Three.js viewer (`Guptaji_Cafe_3D_Model_v2_5.html`) with:
  - Local bundled Three.js r128 (`./vendor/three.min.js`) as the primary loader so it doesn't stall on third-party CDNs
  - Multi-CDN fallback + 8s timeout safeguard if the local script fails
  - Open Graph metadata for clean sharing previews on WhatsApp/browsers
  - WebGL context-loss recovery message
- `vendor/three.min.js` — Three.js r128 bundled locally for fast, reliable loading
- `.nojekyll` — Serves static files directly on GitHub Pages
