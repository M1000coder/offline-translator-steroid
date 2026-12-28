# 🌍 Offline Translator Steroid

**A phrasebook translator that works with no network.**

Built for travel without data: 90 curated words and phrases in English, Français, Español, Deutsch, Italiano and Português — every language pair, exact-phrase matching first, then word by word, with saved phrases and optional voice playback from your device.

![Offline Translator Steroid](assets/hero.svg)

## Proof it translates, not decorates

- "thank you" English → Français gives **merci**; "where is" → Español gives **dónde está**.
- Unknown words are shown in [brackets] instead of being invented, and the app reports how many words it knew.
- Searchable phrasebook, one-tap swap, copy button, saved phrases kept on this device.

The test suite checks the dictionary size, all 6 languages on every entry, the controls and zero external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/offline-translator-steroid/

## Honest limits

- A curated phrasebook, not full machine translation: grammar and long sentences are out of scope.
- Voice playback depends on the voices installed on your device.
- Nothing is uploaded: no tracking, works offline after first load.
