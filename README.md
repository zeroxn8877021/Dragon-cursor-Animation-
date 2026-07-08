# Dragon Cursor Effect

A smooth, physics-based dragon that follows your cursor — built with pure vanilla JavaScript and inline SVG. No libraries, no dependencies.

## Features

- Segmented dragon body made of SVG `<use>` elements (head, fins, spine segments)
- Smooth follow-the-cursor animation using inertia/lerp-based motion
- Idle animation — the dragon drifts in a lissajous curve when the cursor is still
- Fully responsive, resizes with the viewport
- Zero dependencies — just HTML, CSS, and JS

## Demo

Open `index.html` in any modern browser and move your mouse. The dragon (40 segments) chases your pointer with a natural, tail-like motion.

## Project Structure

```
├── index.html   # SVG defs for dragon head, fins, and spine segments
├── style.css    # Fullscreen canvas styling
└── script.js    # Animation engine (pointer tracking + segment physics)
```

## How It Works

- `script.js` maintains an array of 40 segments (`elems`), each tracking its own x/y position.
- Every frame (`requestAnimationFrame`), the head segment eases toward the pointer position.
- Each following segment eases toward the segment ahead of it, creating a chain/tail effect.
- When the pointer is idle, a lissajous curve (`cos(3t)`, `sin(4t)`) drives a subtle idle drift.
- SVG `<use>` elements reference pre-defined shapes (`Cabeza` = head, `Aletas` = fins, `Espina` = spine) and are transformed (translate/rotate/scale) per frame for the segmented look.

## Usage

Clone the repo and open `index.html` — that's it, no build step required.

```bash
git clone https://github.com/<your-username>/dragon-cursor-effect.git
cd dragon-cursor-effect
```

Then open `index.html` in your browser, or serve it with any static server:

```bash
npx serve .
```

## Author

Built by **Zerox** — independent developer & designer working across game development, web development, and UI/UX.

## License

MIT © Zerox
