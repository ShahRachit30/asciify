# ASCII Studio

Turn a live webcam feed or any image into ASCII art, right in the browser. One HTML file, no dependencies, no build step, and nothing is uploaded anywhere: all processing happens locally in your browser.

**[Live demo](https://shahrachit30.github.io/asciify/)**

## Features

- **Sources:** webcam (with mirror toggle) or image upload / drag-and-drop
- **Character sets:** classic, dense (70 characters), blocks, binary, minimal, and a custom word or phrase
- **Color modes:** green terminal, amber, white, full color, duotone, Gameboy, synthwave
- **Tone controls:** columns (resolution), brightness, contrast, gamma, threshold, invert, ordered dithering
- **Effects:** Sobel edge detection (draws `| - / \` lines), motion trails, glitch
- **Presets:** nine built-in looks plus a Randomize button
- **Export:** save as PNG, copy as text, or save as `.txt`

## Run it locally

1. Download `index.html` (or `ascii-studio.html`).
2. Double-click it to open in a modern browser (Chrome, Edge, Firefox, Safari).
3. Click **Start webcam** and allow camera access, or click **Upload image**.

## Browser notes

- The webcam needs HTTPS or `localhost`. Opening the file directly from disk also works in most browsers.
- If camera access is denied or blocked (for example inside an embedded preview), use image upload instead.
- Higher column counts look more detailed but are slower, especially with the webcam.

## Tips

- Dark subjects on a light background look better with **Invert** turned on.
- Raise **Contrast** for punchier results with fewer characters.
- **Edges** at around 90% with the "Minimal" set gives a line-art look.
- Fewer columns plus **Blocks** and **Dithering** gives a chunky retro look.

## License

MIT. See the [LICENSE](LICENSE) file for details.
