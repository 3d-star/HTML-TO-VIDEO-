# Rush Render Studio

A static browser-based HTML animation to video converter starter project.

## Run locally
Open `index.html` in a modern browser with internet access. The app loads html2canvas and FFmpeg.wasm from jsDelivr CDN.

## Publish on GitHub Pages
1. Create a new public GitHub repository, e.g. `rush-render-studio`.
2. Upload `index.html` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL to appear.

## Use
1. Paste a complete HTML document or choose an `.html` file.
2. Click Preview animation.
3. Choose duration, FPS, resolution, and WebM or MP4.
4. Click Export video and keep the browser tab open.

## Important limitations
- Export is performed on-device in the browser; no server is provided.
- MP4 uses FFmpeg.wasm and can be slow or memory-intensive, especially on phones.
- HTML capture uses html2canvas. Some CSS effects, WebGL/canvas, video, audio, cross-origin images/fonts, and complex animations may not be captured accurately.
- WebM recording depends on browser MediaRecorder support. MP4 conversion requires WebAssembly support and sufficient memory.
- Use trusted HTML only. The preview iframe runs supplied scripts.
- This is a starter project, not a guarantee of production-grade capture for every HTML animation.
