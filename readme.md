# Encrypted Voice Call App

A lightweight, browser-based peer-to-peer voice calling application with end-to-end encryption via WebRTC's built-in DTLS-SRTP security. No installs, no accounts — just open and call.

---

## Features

- **End-to-End Encrypted Audio** — All voice data is encrypted using DTLS-SRTP before leaving your device
- **Peer-to-Peer Connection** — Audio streams travel directly between browsers; no media passes through a server
- **Volume Control** — Adjust remote audio volume during active calls
- **Auto-generated Peer IDs** — Unique IDs created on load; share yours to receive calls
- **One-click Copy** — Copy your Peer ID to clipboard instantly
- **Dark Mode Support** — Automatically adapts to system theme
- **Mobile Friendly** — Responsive layout works on phones and tablets

---

## How It Works

### Encryption (DTLS-SRTP)

WebRTC enforces encryption on all media streams by default:

1. **DTLS (Datagram Transport Layer Security)** — Performs a cryptographic handshake to establish a shared secret key between the two peers.
2. **SRTP (Secure Real-time Transport Protocol)** — Encrypts all audio packets using AES-128 before transmission.
3. Only the intended recipient can decrypt the audio — not relay servers, not PeerJS, not anyone else.

### Signaling (PeerJS)

[PeerJS](https://peerjs.com/) is used to exchange connection metadata (SDP offers/answers and ICE candidates) between peers. Only this setup information touches PeerJS servers — **audio never does**.

---

## Getting Started

### Prerequisites

- A modern browser with WebRTC support (Chrome, Firefox, Edge, Safari)
- Microphone access
- An internet connection

### Running the App

The app is a single self-contained HTML file — no build step or server required.

```bash
# Option 1: Open directly in your browser
open index.html


---

## Making a Call

1. Open the app — your **Peer ID** is auto-generated and shown on screen.
2. Share your Peer ID with the person you want to call (use the **Copy** button).
3. Enter their Peer ID in the **"Call peer ID"** field and press **📞 Call** (or hit Enter).
4. The recipient allows microphone access and the call connects automatically.
5. Use the **volume slider** to adjust the remote audio level during the call.
6. Click **End call** to hang up.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Voice/Audio | WebRTC (browser native) |
| Encryption | DTLS 1.2 + SRTP (AES-128) |
| Signaling | PeerJS v1.5.2 |
| NAT Traversal | STUN (PeerJS default servers) |
| UI | Vanilla HTML/CSS/JavaScript |

---

## Project Structure

```
index.html        # Entire application (single file)
README.md         # This file
```

---

## Limitations

- **No TURN server by default** — Calls may fail on highly restrictive NAT/corporate networks.
- **No persistent IDs** — Peer IDs regenerate each page load.
- **No multi-party calls** — Supports 1-to-1 calls only.
- **Audio only** — No video stream. See the companion **Encrypted Video Call App** for video support.

---

## Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome 74+ | ✅ Full |
| Firefox 66+ | ✅ Full |
| Edge 79+ | ✅ Full |
| Safari 14.1+ | ✅ Full |
| IE / Legacy | ❌ Not supported |

---

## License

 free to use, modify, and distribute.