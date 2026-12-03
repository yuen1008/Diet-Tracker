# HandScale Diet Tracker

[English](README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Português](README.pt-BR.md) | [Türkçe](README.tr.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md) | [Русский](README.ru.md)

A browser-based diet tracker: upload a photo containing your food and hand, then Gemini uses your hand measurements to estimate portion size and nutrition.

## Features

- Calculates daily calorie and macro targets from your profile
- Uses hand length and palm width as a photo scale reference
- Analyzes meal images with Gemini Vision
- Keeps meal logs, daily totals, and a calendar
- Falls back to browser-only storage when Firebase is not configured

## Run locally

From the project folder, run:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

You can open `index.html` directly, but a local server provides more reliable browser API access.

## Set up a free Gemini API

1. Open [Google AI Studio](https://aistudio.google.com/app/apikey) and create a Gemini API key.
2. In the app, open **API & Local Setup**.
3. Paste and save your key.
4. Under **Profile Setup**, enter your profile, hand length, and palm width in centimeters.
5. On the Dashboard, upload a photo with the food and your hand in the same frame, then analyze it.

Your API key is stored only in the current browser's localStorage; it is not written to this repository or GitHub Pages files. Never put a key in `index.html`, commit it to Git, or save it on a shared computer.

## Publish with GitHub Pages

1. Create a GitHub repository and push `index.html` and the README files to its default branch.
2. In **Settings → Pages**, select that branch's root folder as the publishing source.
3. Open the site URL GitHub provides.
4. Each visitor adds their own Gemini API key in their browser; keys are never deployed with the site.

## Data and privacy

- In local mode, profile and meal logs exist only in that browser; clearing site data removes them.
- With Firebase configuration injected by the host environment, the app uses Firebase to save profile and meals.
- Nutrition and portion results are AI estimates, not medical or professional nutrition advice.
