# Phone Camera Control — التحكم في كاميرات الموبايل


Turn several phones into live cameras controlled from one laptop dashboard. Open the program on the laptop, scan the QR code with each phone, and every phone camera appears in the dashboard — switch front/back camera, toggle the torch, zoom, mute, record, and take snapshots, all remotely.

حوّل عدة موبايلات إلى كاميرات بث مباشر تتحكم فيها من لوحة واحدة على اللابتوب. افتح البرنامج على اللابتوب، امسح رمز QR بكل موبايل، وستظهر كاميرا كل موبايل في اللوحة — بدّل الكاميرا الأمامية والخلفية، شغّل الفلاش، قرّب، اكتم الصوت، سجّل، والتقط صورًا، كل ذلك عن بُعد.

## Features

- **Multi-phone dashboard** — grid of live feeds plus a program (main) view
- **Zero-step pairing** — scan the QR code or type the 6-character session code
- **Per-phone controls** — front/back switch, torch, zoom, mic mute, disconnect, battery indicator
- **Recording & snapshots** — record the program feed (WebM download) and capture PNG snapshots
- **Laptop cameras too** — add the laptop webcam, USB webcams, or an HDMI capture card (real cameras) as a local feed
- **Two pairing routes** — automatic signaling over public MQTT brokers (with fallbacks), plus a broker-free QR pairing mode
- **Arabic / English UI** — full RTL/LTR toggle, custom logo upload
- **Private by design** — video flows peer-to-peer over WebRTC; signaling carries only connection setup, never video

## How to use

1. Open the program link on your laptop and choose **Dashboard**. A session code and QR code appear.
2. On each phone, scan the QR code (or open the link and type the session code), allow camera + microphone, and start streaming.
3. Control every phone from the dashboard. Record the program feed or take snapshots anytime.

## Tech

Single self-contained HTML file: WebRTC (getUserMedia + RTCPeerConnection), MQTT-over-WebSocket signaling with broker fallbacks, QR pairing with compressed SDP codes, MediaRecorder for capture. No build step, no server of your own — host the file anywhere static (e.g. GitHub Pages).

## Notes

- HTTPS is required for camera access (GitHub Pages provides it).
- Phones stay awake while streaming (Wake Lock where supported).
- Recording downloads as WebM; convert to MP4 if your editor needs it.
