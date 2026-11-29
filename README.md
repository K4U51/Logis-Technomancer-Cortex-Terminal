# LOGIS-TECHNOMANCER CORTEX // MARS PATTERN (v1.3)

> *++ Praise be to the Omnissiah, Lord of All Machines.  
> May the Motive Force sustain this cogitator and keep its Machine Spirit tranquil. ++*

[![Live Terminal](https://img.shields.io/badge/NOOSPHERE_UPLINK-ONLINE-29ff29?style=for-the-badge&labelColor=051005)](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/)
![Architecture](https://img.shields.io/badge/ARCHITECTURE-SINGLE--FILE_HTML5-29ff29?style=for-the-badge&labelColor=051005)
![Dependencies](https://img.shields.io/badge/DEPENDENCIES-ZERO-29ff29?style=for-the-badge&labelColor=051005)

**Access the Live Cogitator:** [https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/)

---

## Overview

**Logis-Technomancer Cortex** is a self-contained, zero-dependency **Adeptus Mechanicus green-phosphor CRT terminal** (`index.html`) engineered with pure HTML, CSS, and vanilla JavaScript. 

Designed as a Mars-pattern diagnostic console, it pairs authentic retro-industrial aesthetics—curved CRT scanlines, `#29ff29` phosphor bloom, a live Motive Force oscilloscope, and a tactile lower-bezel switch deck—with real-time **Server-Sent Events (SSE)** token streaming from modern free-tier LLM endpoints.

---

## Quick Start

1. **Launch the Terminal:** Open the [Live Noosphere Terminal](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/) in any modern browser, or open `index.html` directly from disk. No build steps, bundlers, or servers are required.
2. **Establish a Vox-Link:** Click **`VOX-LINK`** on the lower bezel to open the configuration modal.
3. **Select a Provider & Model:** Choose between **Google AI Studio** or **OpenRouter**, pick a preset model (or enter a custom model ID), and paste your API key into **Sacred Cipher Key**.
4. **Bless & Transmit:** Click **`[BLESS & SAVE]`**, type your prompt into the **`CMD >`** line, and press **`Enter`** or **`TRANSMIT`**.

---

## Terminal Anatomy & Features

### 1. Chassis & Phosphor CRT Display
* **Authentic CRT Emulation:** High-contrast `#29ff29` green phosphor typography layered over radial screen curvature, subtle scanline overlays, and bezel vignette shading.
* **Custom Vector Iconography:** Split-axis **Opus Machina (Cog-Skull)** emblem in the top telemetry header and a geometric **Imperial Aquila** in the diagnostic pane.
* **Persistent Telemetry Readouts:**
  * **Upper Header:** Displays `LOGIS-TECHNOMANCER CORTEX // MARS PATTERN` alongside live `VOX` and `PWR` status LEDs.
  * **Lower Footer:** Streams link status (`DATA-STREAM // NOX-TERRA // ACTIVE`), encrypted comm-log tags (`AETHELGARD/OMNICRON/784`), and a live badge showing your active provider and model.

### 2. Left Pane: Machine Spirit Telemetry
* **Dynamic State Indicators:** Monitors `SYSTEM STATUS: NOMINAL` and `MACHINE SPIRIT: ALERT`, shifting automatically to `TRANSMITTING` and `COMMUNING` during active token streams.
* **Motive Force Oscilloscope:** Real-time HTML5 `<canvas>` waveform rendering harmonic fluctuations that spike in amplitude when data is actively streaming.
* **Reactor & Core Metrics:** Tracks simulated reactor output (`POWER: 74%`), thermal load (`TEMP: 48°C`), and cogitator designation (`CORE: CATA-LOGIS // 8891`).

### 3. Right Pane: Console & In-Screen Command Line
* **Multi-Turn Transcript Log:** Framed with corner targeting reticles and a blinking phosphor cursor, echoing your inputs (`CMD > ...`) above streamed responses while retaining session context.
* **Integrated `CMD >` Prompt Bar:** Embedded directly into the bottom edge of the CRT screen with a glowing caret and inline `[EXEC ↵]` trigger. Clicking anywhere in the right console automatically focuses the input line.

### 4. Lower Bezel: Rite Actuation Bank
Mounted beneath the CRT glass is a recessed iron-and-brass mechanical switch deck with beveled keycaps, press travel, and status pips:

| Switch | Function |
| :--- | :--- |
| **`TRANSMIT`** | Dispatches the current `CMD >` query over an SSE stream (`stream: true`). |
| **`ABORT`** | Surfaces during active streams to sever the connection via `AbortController`. |
| **`TEST STREAM`** | Runs a local character-by-character Mechanicus data-chant simulation without using API quota. |
| **`PURGE BUFFER`** | Wipes the terminal log, resets conversation memory, cancels active streams, and refocuses `CMD >`. |
| **`VOX-LINK`** | Opens the Noosphere configuration modal (status pip shifts from amber to green once a key is saved). |

---

## Noosphere Configuration (`VOX-LINK`)

Clicking **`VOX-LINK`** opens **++ VOX-LINK NOOSPHERE CONFIG ++**, allowing you to connect directly to OpenAI-compatible chat completion endpoints:

* **Google AI Studio (Free Tier)**
  * **Endpoint:** `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`
  * **Included Presets:** `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.1-flash-lite`
* **OpenRouter (Free Router & `:free` Models)**
  * **Endpoint:** `https://openrouter.ai/api/v1/chat/completions`
  * **Included Presets:** `openrouter/free`, `nvidia/nemotron-3.5-lightning:free`, `google/gemma-4-31b-it:free`
* **Custom Model Override:** Enter any supported model slug in the override field below the dropdown.
* **Machine Spirit Persona:** Customize the system prompt to shape the cogitator's tone, liturgical framing, or analytical behavior.

### Client-Side Privacy & Storage
All configuration values—provider, model, API key, and system prompt—are saved exclusively in your browser's `localStorage` under the `mars_cortex_*` namespace. Keys are never transmitted anywhere other than your chosen LLM endpoint and are never committed to the repository. Use **`[PURGE KEY]`** inside the modal at any time to wipe your credentials from browser storage.

---

> *++ Thought begets heresy; heresy begets retribution.
> Keep the cooling vents clear and the sacred code intact. ++*
