# LOGIS-TECHNOMANCER CORTEX // MARS PATTERN (v1.0)
> *++ Praise be to the Omnissiah, Lord of All Machines. May the Motive Force sustain this cogitator and keep its Machine Spirit tranquil. ++*

## Overview
A self-contained, single-file **Adeptus Mechanicus green-phosphor CRT cogitator interface** (`index.html`). Built with pure HTML, CSS, and vanilla JavaScript, it renders an archaic Mars-pattern diagnostic terminal complete with weathered chassis framing, curved CRT scanlines, phosphor bloom, and a live response console.

---

## Sacred Architecture & Features

### 1. Visual & Liturgical Display
* **Phosphor CRT Emulation:** High-contrast `#29ff29` green phosphor glow layered over radial screen curvature, subtle scanline overlays, and vignette shading.
* **Custom Vector Iconography:**
  * **Opus Machina (Cog-Skull):** Precision split-axis vector emblem housed in the upper-left telemetry header.
  * **Imperial Aquila:** High-contrast geometric two-headed eagle stationed in the left diagnostic pane.
* **Persistent Telemetry Banners:**
  * **Header:** Displays `LOGIS-TECHNOMANCER CORTEX // MARS PATTERN` alongside the secondary `COG-SKULL` status indicator.
  * **Footer:** Streams active link telemetry (`DATA-STREAM // NOX-TERRA // ACTIVE`) and encrypted comm-log identifiers (`AETHELGARD/OMNICRON/784`).

### 2. Left Diagnostic Pane (Machine Spirit Telemetry)
* **System & Spirit Readouts:** Monitors operational state (`SYSTEM STATUS: NOMINAL` / `MACHINE SPIRIT: ALERT`).
* **Live Oscilloscope:** Real-time HTML5 `<canvas>` waveform rendering harmonic Motive Force fluctuations.
* **Core Metrics:** Displays reactor output (`POWER: 74%`), thermal load (`TEMP: 48°C`), and logic-engine designation (`CORE: CATA-LOGIS // 8891`).

### 3. Right Console Pane (Vox & Data Output)
* **Blank Response Workspace:** Framed with corner targeting reticles and a blinking phosphor cursor ready to receive streamed text or AI/API responses.
* **Built-In Transmission Controls:**
  * **`[TEST STREAM]`:** Simulates an incoming Mechanicus data-chant transmission character-by-character.
  * **`[CLEAR]`:** Purges the active buffer and resets the cursor.
  * **Direct Input Bar:** Allows manual entry of custom cant, logs, or queries directly onto the phosphor screen.

---

## Rites of Activation (Usage)

1. **Direct Awakening:** Open `index.html` in any modern web browser—no build steps, external fonts, or dependencies are required.
2. **Integrating External Data Streams:** To pipe live text or LLM responses into the right-hand console programmatically, target the output container element in JavaScript and append or stream text directly into the response buffer.
3. **Maintaining the Machine Spirit:** Altering core CSS variables (`--phosphor`, `--phosphor-dim`, `--bg-screen`) allows rapid recalibration between classic Mars green and Forge World amber phosphor outputs without disturbing the underlying layout geometry.

---

*++ Thought begets heresy; heresy begets retribution. Keep the cooling vents clear and the sacred code intact. ++*

https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/
