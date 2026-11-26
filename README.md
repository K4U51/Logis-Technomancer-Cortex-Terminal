# LOGIS-TECHNOMANCER CORTEX // MARS PATTERN (v1.1)
> *++ Praise be to the Omnissiah, Lord of All Machines. May the Motive Force sustain this cogitator and keep its Machine Spirit tranquil. ++*

**Live Noosphere Terminal:** [https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/](https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/)

## Overview
A self-contained, single-file **Adeptus Mechanicus green-phosphor CRT cogitator interface** (`index.html`) hosted on GitHub Pages. Built with pure HTML, CSS, and vanilla JavaScript, it renders a Mars-pattern diagnostic terminal complete with weathered chassis framing, curved CRT scanlines, phosphor bloom, a live Motive Force oscilloscope, and real-time Server-Sent Events (SSE) token streaming from free-tier LLM endpoints.

---

## Sacred Architecture & Features

### 1. Visual & Liturgical Display
* **Phosphor CRT Emulation:** High-contrast `#29ff29` green phosphor glow layered over radial screen curvature, subtle scanline overlays, and vignette shading.
* **Custom Vector Iconography:**
  * **Opus Machina (Cog-Skull):** Precision split-axis vector emblem housed in the upper-left telemetry header.
  * **Imperial Aquila:** High-contrast geometric two-headed eagle stationed in the left diagnostic pane.
* **Persistent Telemetry Banners & Chassis Readouts:**
  * **Header:** Displays `LOGIS-TECHNOMANCER CORTEX // MARS PATTERN` alongside the secondary `COG-SKULL` indicator and `VOX` / `PWR` status LEDs.
  * **Footer:** Streams active link telemetry (`DATA-STREAM // NOX-TERRA // ACTIVE`), encrypted comm-log identifiers (`AETHELGARD/OMNICRON/784`), and a live badge showing the active provider and model.

### 2. Left Diagnostic Pane (Machine Spirit Telemetry)
* **System & Spirit Readouts:** Monitors operational state (`SYSTEM STATUS: NOMINAL` / `MACHINE SPIRIT: ALERT`), shifting dynamically to `TRANSMITTING` and `COMMUNING` during active streams.
* **Live Oscilloscope:** Real-time HTML5 `<canvas>` waveform rendering harmonic Motive Force fluctuations that boost amplitude during active transmissions.
* **Core Metrics:** Displays reactor output (`POWER: 74%`), thermal load (`TEMP: 48°C`), and logic-engine designation (`CORE: CATA-LOGIS // 8891`).

### 3. Right Console Pane (Vox & Data Output)
* **Blank Response Workspace:** Framed with corner targeting reticles and a blinking phosphor cursor ready to receive streamed text or AI/API responses.
* **Built-In Transmission & Link Controls:**
  * **Direct Input Bar & `[TRANSMIT]`:** Sends queries over SSE streaming (`stream: true`) while preserving multi-turn session history and echoing prompts above responses.
  * **`[ABORT]`:** Cancels an in-flight stream via `AbortController` and marks the transmission aborted.
  * **`[TEST STREAM]`:** Simulates an incoming Mechanicus data-chant transmission character-by-character.
  * **`[CLEAR]`:** Purges the active buffer, clears conversation history, aborts active requests if needed, and resets the cursor.
  * **`[VOX-LINK CONFIG]`:** Opens the Noosphere configuration modal to manage provider, model, API key, and system persona settings.

---

## Rites of Activation & Noosphere Link (Usage)

1. **Direct Awakening or GitHub Pages Access:** Open `https://k4u51.github.io/Logis-Technomancer-Cortex-Terminal/` directly in a browser or open `index.html` locally—no build steps, external fonts, or dependencies are required.
2. **Configuring Free LLM Endpoints (`[VOX-LINK CONFIG]`):**
   * **Google AI Studio (Free Tier):** Connects to `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` with presets for `gemini-3.5-flash-lite`, `gemini-3.8-flash`, and `gemini-3.1-flash-lite`.
   * **OpenRouter (Free Router & `:free` Models):** Connects to `https://openrouter.ai/api/v1/chat/completions` with presets for `openrouter/free`, `nvidia/nemotron-3.5-lightning:free`, and `google/gemma-4-31b-it:free`, plus a custom model ID override field.
   * **Browser-Local Key Storage:** Your API key, selected provider/model, and Machine Spirit system prompt are saved strictly in `localStorage` (`mars_cortex_*`) so no secrets are ever stored in the repository. Use `[PURGE KEY]` at any time to wipe the stored key.
3. **Maintaining the Machine Spirit:** Altering core CSS variables (`--phosphor`, `--phosphor-dim`, `--bg-screen`) allows rapid recalibration between classic Mars green and Forge World amber phosphor outputs without disturbing the underlying layout geometry.

---

*++ Thought begets heresy; heresy begets retribution. Keep the cooling vents clear and the sacred code intact. ++*
