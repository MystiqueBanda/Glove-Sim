# Hall Glove FX-4 — Web Audio Gesture Effect Simulator

Interactive browser companion and Web Audio API simulator for **MomoGlove**, a standalone ESP32 and A3144 Hall-effect gesture audio processor. Built to test, visualize, and modulate the four finger-triggered audio effects directly in the browser—no microcontroller or DAW required.

## Features
- **Interactive SVG Glove & Sensor Map:** Click or toggle the Index, Middle, Ring, and Pinky fingers to simulate a thumb magnet pulling digital A3144 Hall sensors `LOW`, complete with a `LATCH` mode for holding gestures.
- **Real-Time Web Audio DSP Chain:**
  - **Index (GPIO 13):** Low-Pass Filter (muffled, adjustable cutoff `200 Hz – 20 kHz`)
  - **Middle (GPIO 14):** High-Pass Filter (thin, adjustable cutoff `20 Hz – 3 kHz`)
  - **Ring (GPIO 27):** Delay / Echo (`0% – 100%` mix, `50 – 900 ms` delay time)
  - **Pinky (GPIO 33):** Reverb / Space (`0% – 100%` mix)
- **Live Logarithmic Spectrum Analyzer:** Real-time `20 Hz – 20 kHz` frequency spectrum display showing live filter cutoffs and harmonic shifts.
- **Built-in Synth & Custom Audio Upload:** Test effects immediately using the built-in 48 kHz synth loop or load your own `.mp3` / `.wav` audio file.
- **Boutique Hardware UI & Themes:** Switch between **Espresso**, **Blush**, **Matcha**, and **Studio** color themes, monitor simulated `115200` baud serial output, or run the automated **Self-Test** routine.

## Getting Started

### Run Locally
Because this is a zero-dependency vanilla HTML/CSS/JS web app, you can run it with any local static server:

```bash
git clone [https://github.com/MystiqueBanda/hall-glove-fx4.git](https://github.com/MystiqueBanda/hall-glove-fx4.git)
cd hall-glove-fx4
npx serve .
