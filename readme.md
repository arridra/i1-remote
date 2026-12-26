# Impossible I-1 Web BLE Remote

A lightweight, single-file Web Bluetooth (BLE) remote controller for the **Impossible I-1** instant camera. Runs directly in the browser via GitHub Pages — works on desktop (Chrome, Edge, Opera) and on iPhone/iPad via the **Bluefy** Web BLE browser.

Built by reverse-engineering the Impossible I-1 BLE protocol (Nordic UART Service) to provide a reliable, modern alternative to the discontinued official app.

---

## Features

- **Live Camera Telemetry:** Real-time battery voltage (`V` + charge level / USB charging indicator), film counter (`0–8`), film door & pack status, light meter reading, and firmware version.
- **AUTO Reset:** One-tap `AUTO` button resets all manual settings to defaults without triggering the shutter.
- **Manual Mode:**
  - Aperture control (`Step 2`–`Step 9`) with dynamic f-number calculation based on the selected focus zone.
  - Full shutter speed scale (`1/250 s` to `30 s`) with built-in mechanical shutter-limit validation.
  - 5 optical focus zones (`0.3m`, `0.5m`, `1.0m`, `2.2m`, `∞`).
  - Ring flash control: independent sliders for **Direct LEDs (8)** and **Diffused LEDs (4)** (`0–6`), plus `Off / Min / Mid / Max` presets.
- **Timer Mode:** Custom countdown (minutes & seconds + quick presets `3s`, `5s`, `10s`, `30s`, `1m`) supporting both **Auto** and **Manual** shutter modes.
- **T Mode (Bulb):** Indefinite long exposure with live stopwatch, aperture & focus zone selection, and a dedicated **Close Shutter** button.
- **Multi-Exposure & Eject:** Dedicated `ON / OFF` toggle with a held-exposure counter and manual film **Eject** button.
- **Auto-Reconnect:** Automatically recovers from brief BLE drops (e.g., voltage sag during film ejection) while preserving all Manual settings.
- **Offline-Ready:** Includes a Service Worker (`sw.js`) and Web App Manifest (`manifest.json`) for offline use after the first load.
- **Debug Console:** Collapsible BLE log with raw HEX packet sender and Bluefy fallback options.

---

## How to Use

### On iPhone / iPad (iOS)
Safari does not support Web Bluetooth. Use **Bluefy**:
1. Install **Bluefy — Web BLE Browser** from the App Store and grant Bluetooth permissions.
2. **Do not pair** the I-1 in iOS System Settings → Bluetooth. (If it is already listed there, tap `(i)` → *Forget This Device*.)
3. Open your GitHub Pages URL (`https://<username>.github.io/<repo>/`) inside Bluefy and bookmark it.
4. Turn on the I-1, tap **Connect**, and select your camera.
   - *Tip:* If the device list is empty, expand **Log & BLE Options** at the bottom and enable **Show all BLE devices (Bluefy fallback)**.
   - *Tip for long exposures:* Temporarily set iOS *Auto-Lock* to *Never* so iOS does not suspend the BLE connection while the shutter is open in **T Mode**.

### On Desktop (Windows / macOS / Linux)
1. Open the GitHub Pages URL in **Chrome**, **Edge**, or **Opera** (or run locally via `python -m http.server 8000` at `http://localhost:8000`).
2. Make sure the I-1 is **not** paired in your OS Bluetooth settings.
3. Turn on the camera and click **Connect**.

---

## BLE Protocol Overview

The Impossible I-1 communicates over the **Nordic UART Service (NUS)**:
- **Service UUID:** `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
- **TX (Write):** `6e400002-b5a3-f393-e0a9-e50e24dcca9e`
- **RX (Notify):** `6e400003-b5a3-f393-e0a9-e50e24dcca9e`

Outgoing packets follow the structure `0x01 <cmdId> <payloadLen> <payload...>`:

| Command | ID | Description |
| :--- | :--- | :--- |
| Pairing | `0x00` | Required handshake (`00 00 00 00 00 00 00 01`) |
| Status Request | `0x03` | Polls battery, film count, door/pack state, and light meter |
| Auto Shot | `0x05` | Native auto exposure (`0x00` = eject, `0x01` = hold) |
| Bulb / T Open | `0x07` | Opens shutter with focus zone (`1–5`) and aperture step (`2–9`) |
| Bulb / T Close | `0x08` | Closes shutter in T mode |
| Manual Shot | `0x09` | Manual exposure (hold flag, focus, aperture, uint16 LE ms, LEDs) |
| Eject | `0x0B` | Ejects current film sheet |

---

## Deployment (GitHub Pages)

1. Upload all repository files (`index.html`, `manifest.json`, `sw.js`, icons, `.nojekyll`) to the root of a public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
4. Your remote will be live at `https://<username>.github.io/<repo>/` within 1–2 minutes.

---

## Disclaimer

This is an independent, community-built project and is not affiliated with or endorsed by The Impossible Project or Polaroid.