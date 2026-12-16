---
title: "How do I check an RTSP camera or encoder?"
app: srtstreamtester
category: how-to
order: 5
tags: "rtsp, rtsps, ip camera, camera feed, encoder, onvif, port 554, 8554, digest, login, 401, 404, stream path, tcp, udp, vlc, ffplay, packet loss, jitter, keyframe, gop, check feed, new in 1.3"
quick: "On the first setup screen pick Check an RTSP feed, type the rtsp:// address, press Check. Every step goes green or red, and a red step says how to fix it."
related:
  - troubleshooting
  - read-the-numbers
  - watch-a-stream
---

New in 1.3. **Check only — no picture.**

## Run a check

- **Open it:** on the first setup screen, tap **Check an RTSP feed**.
- **Type the address**, like `rtsp://user:password@192.168.1.50:554/stream1`.
- **Press Check.** It takes about 15 seconds.
- **No camera handy?** Tap **Try the demo feed**.

## What it checks, in order

1. **Address** — it starts with rtsp:// or rtsps://.
2. **Name lookup** — the device's name turns into an address.
3. **Port open** — something answers on the port (554 if none is given).
4. **RTSP answers** — it is an RTSP server, not a web page.
5. **Login** — the user name and password work (Basic or Digest).
6. **Stream found** — the path is right; shows the codec (H.264, H.265…).
7. **Video over TCP** — video actually arrives.
8. **Video over UDP** — video arrives the way most players try first.

The check stops at the first red step.

## A step is red

- **Tap it** for what is wrong and the fix steps.
- **Login red:** many cameras use a separate RTSP or ONVIF account. A password with `@` must be typed as `%40`.
- **Stream found red (404):** the path is wrong. Look up your camera model's RTSP path.
- **Port open red:** RTSP is off on the device, or on another port. The app names other open ports it finds.
- **UDP orange, TCP green:** a firewall drops UDP. Set your player to **RTSP over TCP**.

## Simple or Engineering

- **Simple:** the steps as a green/red list, with fixes.
- **Engineering:** each step's time in ms, the stream description, and the raw exchange.
- **Switch** at the top of the results.

## Free or Pro

- **Free:** the whole check.
- **SRT Tester Pro** adds the measured numbers: **packet loss, jitter, bitrate, frame rate, picture size, keyframe gap**.
- **Loss is measured over UDP.** TCP resends what is lost, so it never shows loss.
