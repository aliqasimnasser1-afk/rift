<div align="center">

<img src="assets/logo.svg" width="150" alt="RIFT logo">

# RIFT

**A direct portal between your phone and your computer.**

[**Open the app ↗**](https://aliqasimnasser1-afk.github.io/rift/) · [العربية](README.ar.md)

<img src="docs/screenshot.jpg" width="820" alt="RIFT pairing screen with a QR code and a six-character device code">

</div>

Open the site on two devices, scan the QR code, and send photos, videos, files, folders and text in both directions. There is no account and nothing to install.

## Features

- **Quick pairing:** scan the QR code with your phone camera, or type a 6-character code
- **Trusted devices:** after the first pairing, both devices reconnect automatically
- **Resumes transfers:** if the connection drops mid-file, it continues from the same point
- **Large files:** saved to storage as they arrive, in browsers that support it
- **Whole folders:** arrive as a single ZIP file
- **Optional compression** for photos and videos on slow connections
- **Built-in gallery** for received photos and videos
- **Notifications**, sound and vibration when a file arrives
- Arabic and English, on any screen size, installable as an app (PWA)

## How it works

1. Each device gets a short code. A [PeerJS](https://peerjs.com) server uses it only to introduce the two devices to each other.
2. The devices then open an encrypted WebRTC connection, and files travel over 4 parallel data channels.
3. The receiver writes each file to a folder you choose or to browser storage, and falls back to memory if neither is available.

Your files are never stored on a server. If your network blocks direct connections, the encrypted data passes through a TURN relay instead. That is slower, and the app shows **Via relay** when it happens. To get a direct connection back, put both devices on the same Wi-Fi and turn off any VPN.

## Run locally

RIFT is plain HTML, CSS and JavaScript with no build step. Serve the folder with any static server:

```bash
git clone https://github.com/aliqasimnasser1-afk/rift.git
cd rift
python -m http.server 8000      # http://localhost:8000
```

To try it from your phone, host it over HTTPS (GitHub Pages works). Some browser features need a secure connection.

## Project structure

| Path | Purpose |
|---|---|
| `index.html`, `style.css` | Interface |
| `app.js` | Pairing, transfer, resume and storage |
| `i18n.js` | Arabic and English text |
| `sw.js` | Notifications and app installation |

## Built with

WebRTC · [PeerJS](https://peerjs.com) · [QRCode.js](https://github.com/davidshimjs/qrcodejs) · [fflate](https://github.com/101arrowz/fflate)
