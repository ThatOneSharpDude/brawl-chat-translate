# brawl-chat-translate

A single-page mockup of a Brawl Stars-style club chat with a one-click "translate" toggle, built to demo the idea in a short video.

## What it does

Shows a club chat where members write in different languages. Translation can be toggled for the whole chat or per message, and the display language can be switched between nine languages (English, Spanish, Portuguese, Arabic, Korean, Turkish, Indonesian, German, French). The messages and their translations are hard-coded sample data; nothing is sent to a translation service.

Keys: `T` toggles translation, `H` hides the language row, `1`-`9` pick a language. Clicking a bubble flips just that message.

## Run it

No build step and no dependencies. Open `index.html` in a browser:

```
start index.html
```

To change the sample club, edit the `MSGS` array near the top of the `<script>` block.

## Layout

- `index.html` - the whole app (HTML, CSS and JavaScript in one file)
- `script.md` - the voiceover and shot script for the demo video

## Stack

Plain HTML, CSS and vanilla JavaScript.
