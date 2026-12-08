# ImageAR Studio (Local Prototype)

A browser-based image-tracking AR video demo. Upload one target image and one video, compile the image target, then start the camera scanner. When the camera recognizes the target, the video is rendered over it.

## Run it

1. Extract the ZIP.
2. Open a terminal in this folder.
3. Start a local web server:
   - Python: `python -m http.server 8000`
   - Or VS Code: install/use Live Server.
4. Open `http://localhost:8000` in Chrome or Edge.
5. Upload a detailed JPG/PNG target and an MP4 video.
6. Click **Compile target image**, wait for completion, then **Start AR scanner**.
7. Allow camera access and point the camera at the printed target image.

## Important

- This prototype uses MindAR.js and Three.js from public CDNs, so an internet connection is required when loading the page.
- Camera access requires HTTPS or localhost.
- Uploaded files are kept as browser object URLs for the current session; they are not sent to a server.
- The QR section creates a QR code for a URL you provide. It does not embed the uploaded image/video or transfer local files to another phone. For multi-device use, host the app and media assets online, or serve it over your LAN with a reachable IP address.
- Mobile browsers may block autoplay with sound. The default is muted playback; users can unmute after playback begins.
- Image tracking works best with sharp, detailed, non-repetitive images with good lighting.

## Stack

- MindAR.js image compiler and image tracking
- Three.js video texture
- HTML, CSS, JavaScript
- QRCode.js

## Known prototype limitation

The video plane uses a 16:9 aspect ratio. This is a starter prototype, not a production content-management platform. It currently handles one target image and one video per session.
