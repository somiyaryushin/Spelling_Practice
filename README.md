# Spelling Practice

A single-file spelling trainer that runs entirely in your browser. No build step, no server, no account.

## Features

- **Import words**: paste a list separated by new lines, commas or spaces. Duplicates are skipped automatically.
- **Spelling test**: each word is spoken aloud (Web Speech API) with replay, a hint option, and instant feedback.
- **Two lists**: *Words I Know* and *Words I Don't Know*. Move words between them or send them back to the queue.
- **Missed-word practice**: a word moves to *Words I Know* after 5 clean spellings in a row. A mistake resets its count.
- **Definitions and example sentences**: fetched with your own AI key when you import words (the target word is hidden on screen).
- **Voice picker**: choose any English voice installed on your device, British voices first, plus a speed slider.
- **Export**: download each list as a `.txt` file.
- **Auto-save**: everything is stored in your browser's `localStorage`.

## Run it

Open `index.html` in a browser. That's it.

## AI setup (optional)

Definitions and example sentences need an AI provider. Open the **AI for definitions & examples** card and choose one:

| Provider | Notes |
| --- | --- |
| Anthropic (Claude) | Needs an Anthropic API key |
| OpenAI | Needs an OpenAI API key |
| Google Gemini | Needs a Gemini API key |
| Custom | Any OpenAI-compatible service (OpenRouter, Ollama, etc.). Enter its base URL and a model name |

Press **Save**, then **Test connection**. Your key is stored only in your own browser and is sent only to the provider you pick. Never commit an API key to this repository.

## Deploy on GitHub Pages

1. Push these files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://<your-username>.github.io/<repository-name>/`.

## Browser notes

- Voice quality depends on the voices installed on the device. Edge ("Natural" voices), Chrome (Google UK English) and macOS/iOS (Enhanced or Premium voices) sound best.
- Fonts (Lora and Playfair Display) load from Google Fonts and fall back to Georgia if offline.

## License

MIT. See `LICENSE`.
