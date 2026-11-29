# LOGIS-TECHNOMANCER CORTEX // MARS PATTERN (v1.2)
> *++ Praise be to the Omnissiah, Lord of All Machines.
> May the Motive Force sustain this cogitator and keep its Machine Spirit tranquil. ++*

**Live Noosphere Terminal:**
[https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/)

## Overview
A self-contained, single-file **Adeptus Mechanicus green-phosphor CRT cogitator interface** (`index.html`) hosted on GitHub Pages. Built with pure HTML, CSS, and vanilla JavaScript, it renders a Mars-pattern diagnostic terminal complete with an in-screen `CMD >` phosphor prompt, a recessed brass-and-iron mechanical switch bank on the lower bezel, curved CRT scanlines, phosphor bloom, a live Motive Force oscilloscope, and real-time Server-Sent Events (SSE) token streaming from free-tier LLM endpoints.

---

## Sacred Architecture & Features

### 1. Visual & Liturgical Display
* **Phosphor CRT Emulation:** High-contrast `#29ff29` green phosphor glow layered over radial screen curvature, subtle scanline overlays, and vignette shading.
* **Custom Vector Iconography:**
  * **Opus Machina (Cog-Skull):** Precision split-axis vector emblem housed in the upper-left telemetry header.
  * **Imperial Aquila:** High-contrast geometric two-headed eagle stationed in the left diagnostic pane.
* **Persistent Telemetry Banners & Chassis Readouts:**
  * **Header:** Displays `LOGIS-TECHNOMANCER CORTEX // MARS PATTERN` alongside the secondary `COG-SKULL` indicator and `VOX` / `PWR` status LEDs.
  * **Footer:** Streams active link telemetry (`DATA-STREAM // NOX-TERRA // ACTIVE`), encrypted comm-log identifiers (`AETHELGARD/OMNICRON/784`), and a live badge displaying the active provider and model.

### 2. Left Diagnostic Pane (Machine Spirit Telemetry)
* **System & Spirit Readouts:** Monitors operational state (`SYSTEM STATUS: NOMINAL` / `MACHINE SPIRIT: ALERT`), transitioning dynamically to `TRANSMITTING` and `COMMUNING` during active streams.
* **Live Oscilloscope:** Real-time HTML5 `<canvas>` waveform rendering harmonic Motive Force fluctuations that boost amplitude during active transmissions.
* **Core Metrics:** Displays reactor output (`POWER: 74%`), thermal load (`TEMP: 48°C`), and logic-engine designation (`CORE: CATA-LOGIS // 8891`).

### 3. Right Console Pane & In-Screen Command Line
* **Response Workspace:** Framed with corner targeting reticles and a blinking phosphor cursor, echoing your commands (`CMD > ...`) above streamed responses while preserving multi-turn session history.
* **In-Screen `CMD >` Prompt Bar:** Mounted directly inside the lower edge of the right-hand CRT screen with a glowing phosphor caret and an inline `[EXEC ↵]` trigger. Clicking inside the right console automatically focuses the command line.

### 4. Recessed Bezel Mechanical Switch Deck
Mounted into the lower chassis beneath the CRT bezel is a recessed iron-and-brass **Rite Actuation Bank** featuring beveled keycaps, physical press travel, and status pips:
* **`TRANSMIT`:** Sends the current `CMD >` cant or query over SSE streaming (`stream: true`).
* **`ABORT`:** Appears during active streams to sever the request via `AbortController` and mark the transmission aborted.
* **`TEST STREAM`:** Simulates an incoming Mechanicus data-chant transmission character-by-character.
* **`PURGE BUFFER`:** Clears the on-screen log, resets conversation history, aborts any active stream, and refocuses `CMD >`.
* **`VOX-LINK`:** Opens the Noosphere configuration modal (pip shifts from amber when unconfigured to green once an API key is saved).

---

## How to Use

### 1. Open the Terminal
* Visit **[https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/)** directly in your browser, or open `index.html` locally—no build tools or external dependencies are required.

### 2. Connect a Free LLM Provider (`VOX-LINK`)
1. Click the **`VOX-LINK`** switch on the lower bezel to open **++ VOX-LINK NOOSPHERE CONFIG ++**.
2. Choose your **Noosphere Provider**:
   * **Google AI Studio (Free Tier):** Connects to `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` with presets for `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and `gemini-3.1-flash-lite`.
   * **OpenRouter (Free Router & `:free` Models):** Connects to `https://openrouter.ai/api/v1/chat/completions` with presets for `openrouter/free`, `nvidia/nemotron-3.5-lightning:free`, and `google/gemma-4-31b-it:free`.
3. Optionally enter a **custom model ID** override in the text field below the dropdown.
4. Paste your **API key** into **Sacred Cipher Key (API Key)**. Your provider, model, API key, and **Machine Spirit Persona (System Prompt)** are stored strictly in your browser's `localStorage` (`mars_cortex_*`), never in the GitHub repository.
5. Click **`[BLESS & SAVE]`** to activate the link, or **`[PURGE KEY]`** at any time to remove the stored key.

### 3. Inscribe Cants & Manage Transmissions
* Type your prompt on the **`CMD >`** line inside the screen and press **`Enter`**, click **`[EXEC ↵]`**, or press the **`TRANSMIT`** bezel switch.
* Press **`ABORT`** if you want to cut a stream short mid-response.
* Press **`TEST STREAM`** to verify the CRT phosphor readout and oscilloscope boost without spending API quota.
* Press **`PURGE BUFFER`** to wipe the screen and start a fresh conversation context.

---

>*++ Thought begets heresy; heresy begets retribution. Keep the cooling vents clear and the sacred code intact. ++*
