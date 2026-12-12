# Changelog

## v0.2.1 — 2026-12-12

Wake a sleeping host from the pad.

- **Remote wakeup on the first report.** A suspended USB bus stops polling, so
  a keypress was accepted by the endpoint and never read — indistinguishable
  from the host ignoring the keyboard. When something is queued and the bus is
  down, the device now asks the host to resume and keeps the report queued; the
  10 ms retry delivers it once the bus is up. The request is only made when
  there is something to send and at most every 250 ms, so an idle dongle never
  keeps the host awake.
- **The permission is the host's.** macOS enables `DEVICE_REMOTE_WAKEUP` at
  enumeration. A dongle that resets while the host is asleep cannot wake it
  until the host has been woken once and the device re-plugged — the same rule
  a new USB keyboard follows.

## v0.2.0 — 2026-12-12

Pairing, naming, and a way out of capture.

- **Unique access point name.** The SoftAP is now `keebling-XXXXXX`, the last
  three bytes of its AP MAC, so several dongles can sit in one room without
  advertising the same network. The suffix is public; the code stays the
  password and never appears in the SSID.
- **State-dependent QR.** With a station address the QR hands off to the
  published app with `#h=<address>&t=<code>`, so the phone keeps its internet
  and lands already paired. On the dongle's own access point it carries the
  device URL; with no reachable address it carries the Wi-Fi join payload,
  naming this dongle. `display_qr` refuses anything below 2 px per module
  rather than drawing an unscannable code.
- **Ctrl+Alt+Shift+K leaves keyboard capture.** Esc belongs to the host while
  the keyboard lock is on, and the browser's own way out is a two-second Esc
  hold. The chord is consumed, never typed at the host, and near-misses such as
  Ctrl+Alt+K still go through. Fullscreen is left before the lock is released,
  and a dismissed lock permission (fullscreen without a lock) can be escaped.
- **Origin rule tested on the host.** `web_origin.h/.c` owns the allowlist and
  the match; 36 checks cover case, prefix attacks, `null`, paths, schemes and
  the pointer lifetime that CORS depends on.
- **Icons.** Setup rows, the Back buttons and the tool disclosures use Lucide
  chevrons; no `›`, `‹`, `+` or `−` glyph affordances remain.
- **Firmware CI.** A separate workflow compiles the firmware in the pinned
  `espressif/idf:v5.3.2` image and attaches `keebling-full.bin` plus the
  separate images; releases carry the merged image.

## v0.1.0 — 2026-11-03

First Keebling release.

- ESP32-S3 USB HID bridge: keyboard, mouse, and consumer/media keys over WiFi.
- Browser remote: touchpad, on-screen keyboard, macro Deck, and Setup.
- No software on the target; works at the login screen, in the BIOS, and in recovery.
- QR + 12-character code pairing; SoftAP or station mode.
- 160×80 LCD status and QR screens; BOOT button gestures and panic release.
- Keebling identity: device UI, favicon, PWA icons/manifest, amber accent, LCD mark.
- GitHub Pages landing page at <https://amoshydra.github.io/keebling/>.
