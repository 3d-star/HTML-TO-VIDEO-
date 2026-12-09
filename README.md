# HTML TO VIDEO — Rush Protocols Winter Series
A mobile-friendly, voiceover-led animated Free Fire reel project.

## Publish to GitHub Pages
Upload `index.html` and all five files directly to the repository root:
- `index.html`
- `map.webp`
- `characters-1.webp`
- `characters-2.webp`
- `voiceover.mp3`

Then GitHub repository → Settings → Pages → Deploy from branch → `main` → `/ (root)`.

## Use
Open the published site. Tap Preview from start. Choose resolution, FPS and MP4/WebM, then Export Video. Keep the browser tab open during rendering.

## Notes
Rendering is client-side. MP4 conversion uses FFmpeg.wasm from jsDelivr CDN and may be heavy on phones; WebM is usually faster. The animation uses the supplied voiceover and generated synthetic transition SFX. Test with 720p first on mobile. Use only assets you have permission to use.
