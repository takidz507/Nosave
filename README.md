# NoSave — MVP v0.1

Watch without saving. The sender picks a video file on their device and gets a
link. The receiver opens the link and watches **peer-to-peer (WebRTC)** — the
video is never uploaded to a server. The receiver can comment on timestamps,
request edits, and rate Good/Bad. No account.

One static file: `index.html`. No build step.

## How it works

1. Sender taps **I am the sender → Create link**, picks a video file, presses
   play. The page creates a PeerJS peer with a random code
   (`nosave-xxxxxxxx`) and shows a share link: `…/index.html#join=nosave-xxxxxxxx`.
2. Receiver opens the link (or pastes it / the code on the start screen).
   Their page opens a PeerJS **data connection** to the sender's code first.
3. On that handshake, the sender **calls back with a media stream** captured
   from its own `<video>` element via `captureStream()`. The receiver answers
   receive-only and plays the stream.
4. Comments, edit requests and ratings travel back over the data connection.
   The sender broadcasts its real playback position every second, so receiver
   comments are stamped with the sender's video time (falling back to the
   stream's own `currentTime` before the first broadcast arrives).
5. Quality chips (Full / Light / Heavy) cap the outgoing video bitrate and
   downscale factor via `RTCRtpSender.setParameters()` where supported
   (Light ≈ 800 kbps, Heavy ≈ 250 kbps). If unsupported, the stream still
   works at default quality.
6. Watch mode: **Live** is the real thing. **Normal link** is, in this MVP,
   the same live stream and is labelled as such in the UI — on-demand playback
   while the sender is offline needs storage and comes later.

Signaling uses the free **PeerJS cloud broker**
(`https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js`) plus Google's free STUN
servers. Only signaling metadata touches the broker; video and comments go
directly between the two devices.

## Honest limits

- **No TURN server.** STUN alone cannot punch through every NAT. On some
  strict mobile/carrier networks or symmetric NATs the peer connection will
  fail even though both sides are online. A TURN relay (paid, or a small
  self-hosted coturn) is the fix when this graduates from MVP.
- **`captureStream()` support varies.** Chrome on Android and desktop
  Chrome/Edge/Firefox support it. Some mobile browsers (notably Safari/iOS)
  do not expose `HTMLMediaElement.captureStream`, so sending from those
  browsers shows a fallback message instead of streaming. Receiving works
  much more widely.
- **Screenshots cannot be blocked in a browser.** The receiver gets no file,
  no download button, no context menu, no picture-in-picture, and a visible
  watermark — but a web page cannot stop screenshots, screen recording, or
  filming with another phone. Real protection is the planned Android app with
  `FLAG_SECURE`.
- **The sender must stay online with the page open and the video playing.**
  Pause on the sender = frozen picture for the receiver. Closing the sender
  page kills the link (a fresh visit creates a fresh code).
- Autoplay with sound may be blocked by the receiver's browser; a tap-to-play
  overlay appears in that case.
- One sender can serve several receivers at once (each gets its own call),
  but every viewer costs the sender upload bandwidth — Light/Heavy quality
  matters on Algerian upload speeds.

## Run / test locally

```bash
cd ~/workspace/nosave/app
python3 -m http.server 8000
# open http://localhost:8000/ in two browser windows/tabs
```

- Window A: **I am the sender → Create link**, pick any video file, press play,
  copy the link.
- Window B: paste the link (or open it directly) — video should appear,
  comments/edit requests/ratings from B show up live in A.
- Note: `captureStream` + WebRTC need a secure context or `localhost`;
  `file://` may work in some browsers but is not reliable. For phone testing,
  the page must be served over HTTPS (or via a tunnel) — that deploy step is
  تقي's call, nothing is published yet.

## Phone test checklist (needs تقي)

1. Sender on his OnePlus (Chrome): pick a real montage, press play — does
   `captureStream` work, does audio come through?
2. Receiver on a second device/browser on mobile data (not same Wi-Fi):
   does the PeerJS broker connect, does NAT traversal succeed without TURN?
3. Comment timestamps vs. the sender's actual position.
4. Light vs Heavy quality on real upload speed.
