# CodeAlpha_LanguageTranslator

A simple web-based Language Translation Tool.

## Overview

Type text, pick a source and target language, and get an instant translation. It's a single self-contained HTML file — no build step, no separate files to keep track of, no API key.

## Features

- Text input with a 500-character limit and live character count
- Source and target language selection (20 common languages)
- One-click language swap
- Real-time translation (Google's public translate endpoint, with an automatic fallback to the MyMemory API if the first one fails)
- Copy translated text to clipboard
- Text-to-speech playback of the translation
- Responsive layout for desktop and mobile
- Clear on-screen error messages if something goes wrong

## Project Structure

```
CodeAlpha_LanguageTranslator/
└── index.html   # everything — structure, styling, and logic — in one file
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/CodeAlpha_LanguageTranslator.git
   ```
2. Open `index.html` in any modern web browser (double-clicking it works).

An internet connection is required, since translation happens through a live API call.

## How It Works

1. Type text and choose a source and target language.
2. Click **Translate**. The page calls a translation API and shows the result.
3. If the main service is unreachable, it automatically retries with a backup service.
4. Copy the result or click the speaker icon to hear it read aloud.

## Troubleshooting

If translation doesn't return anything, check the red message that appears under the button — it explains why. The most common causes are an ad-blocker/privacy browser extension blocking the translation request, or no internet connection.
