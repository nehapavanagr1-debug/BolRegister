# BolRegister

A voice-first register for ASHA health workers in India. After a home visit she speaks in Hindi, the app fills in the register entry, reads it back, and she confirms with "सही है".

**Prototype. All patients shown are made-up demo data. It records only what is said. It never diagnoses or gives medical advice. Not an official government system. Not tested with real ASHA workers.**

## Run with Docker
    docker compose up --build
Open http://localhost:3000 in Chrome or Edge.

No API keys, no paid services. React, htm and fonts are bundled in `public/`, so the page loads nothing from the internet.

## Run without Docker
Serve the `public/` folder with any static server, for example `npx serve public`. The microphone needs https or localhost.

## How it works
1. Tap बोलो and speak (Hindi, Hinglish or English).
2. Browser speech recognition turns it into text.
3. A rule-based reader (`localParse` in `public/index.html`) pulls out name, age, visit type, what was given, danger signs and next visit.
4. The entry is shown and read aloud; she taps "सही है" or fixes it by hand.
5. Saved entries live in the browser's local storage (`pr_entries`), with search, copy and print-to-PDF. Names are hidden by default when sharing.

## Limits
- Chrome's voice recognition may send audio to the browser vendor's speech service, so it needs internet. If it fails, she can type the entry.
- The rule-based reader can miss unusual sentences. She can edit every entry.
- To use an AI model for better extraction, set `GEMINI_PROXY` in `public/index.html` to your own server that holds the key. Never put a key in the page.
- Sharing real patient data needs strong privacy rules first.
