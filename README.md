# Universal Charger: Invisible Costs

**ARTD6232 Creative Technologies 1 · Project 0 · Jiaming Xu**

An interactive web piece about an ordinary object I took apart: an old universal battery charger (万能充). Each part opens to show one researched fact about the material, manufacturing, use or waste history that the object hides when it simply works.

- **Live page:** https://yanwugirl.github.io/Boyd-Project-0/charger.html
- **Demo video (53 s):** [media/Project0_Universal_Charger.mp4](media/Project0_Universal_Charger.mp4)
- **Pictorial:** [docs/pictorial/Pictorial_Invisible_Costs_Project0.pdf](docs/pictorial/Pictorial_Invisible_Costs_Project0.pdf)
- 中文说明: [README.zh-CN.md](README.zh-CN.md)

## Video note

Invisible Costs is an interactive web piece about an old universal charger that I took apart. A pixel-art version of the charger opens part by part, and each part shows one researched fact about its materials, manufacture, use or disposal, with its source and limits, loaded from a JSON file. I used my own teardown photographs, Piskel pixel art, HTML, CSS and JavaScript, a small Node.js server and a local language model (gemma3:1b through Ollama) for a clearly labelled 'Ask the charger' reflection. Next, I would add a second, contrasting model voice and a closing gesture where visitors leave their own repair story.

## What I did

- Chose an ordinary object with a story: a universal charger made to reduce waste that became waste once phone batteries were sealed in.
- Took it apart myself and photographed every step from a fixed camera, then turned the photos into a stop-motion film and an exploded view.
- Cut each part out in Photoshop and redrew it as 32 × 32 pixel art in Piskel; the sprites became the buttons of the page.
- Researched one fact per part and wrote, for each, what the source does and does not prove.
- Built the interactive page (opening comic, teardown, charging scene) and an optional local AI reflection that is clearly labelled and kept apart from the facts.

## What you can do

1. **Opening.** A short pixel comic: a phone is at 1%, its charger is broken. Choose what could give the battery another chance. Only the universal charger works.
2. **Look inside.** Click a number (1 Shell, 2 Board, 3 Plug, 4 Contacts, 5 Wires, 6 Lights, 7 Back case). The part moves away and a card shows one fact, a photo of the real part, the source and the limits of that source. Press Esc or *Put it back together* to reassemble.
3. **See the real object come apart.** A stop-motion film made from my own teardown photos.
4. **A little more charge.** Clip in a flat battery, a small battery or rechargeable earphones, plug in, watch the red lights turn green, unplug and use the battery elsewhere.
5. **Ask the charger (local only).** With Ollama running, a small local model (gemma3:1b) answers in the charger's voice, using only the fact on the card. The answer is labelled *AI-generated reflection* so it stays separate from the sourced facts.

## How it works

The page is plain HTML, CSS and JavaScript with no build step. `script.js` reads `data/facts.json`, so facts can be changed without touching the code.


| File | Role |
|---|---|
| `charger.html` | Page structure: object, part buttons, fact card, charging stage |
| `opening.js`, `opening.css` | The four-choice opening comic |
| `script.js` | Loads `data/facts.json` with `fetch()`, handles clicks, part positions, charging states and the model button |
| `style.css` | Two-column layout, part offsets, pixel scaling, frame animation |
| `data/facts.json` | Seven facts, one per part, each with source, link and scope note |
| `server.js` | Small Node.js server: serves the page and forwards `/api/ask` to the local Ollama API |
| `start.cmd` | Windows one-click start: checks Node.js, prepares the model, opens the browser |
| `assets/` | My pixel art (made in Piskel), teardown photos and stop-motion frames |

## Run it locally

1. Install Node.js 18+ (and optionally [Ollama](https://ollama.com/download) with `ollama pull gemma3:1b`).
2. On Windows double-click `start.cmd`, or run `node server.js --open` in this folder.
3. Open the address the window prints (usually http://127.0.0.1:8000/charger.html).

The public GitHub Pages version keeps the teardown, facts and charging. The *Ask the charger* button needs the local server and Ollama, so it only works when run on your own computer.

## Dependencies

| Needed for | Dependency |
|---|---|
| Viewing the page | Any modern browser (works on GitHub Pages without installing anything) |
| Running it locally | Node.js 18 or newer (only built-in modules are used, so there is no `npm install`) |
| *Ask the charger* (optional) | [Ollama](https://ollama.com/download) with the `gemma3:1b` model |
| Making the assets | Piskel (pixel art), Photoshop (cut-outs), a phone camera on a fixed stand |

## File index

| Path | What it is |
|---|---|
| `README.md` | This file |
| `README.zh-CN.md` | The same notes in Chinese |
| `charger.html` | The interactive page |
| `opening.css`, `opening.js` | Opening pixel comic and its four choices |
| `script.js` | Main interaction: parts, fact cards, charging scene, *Ask the charger* |
| `style.css` | Layout, part positions and pixel scaling |
| `data/facts.json` | Seven facts, one per part, each with source, link and scope note |
| `server.js` | Local Node.js server and `/api/ask` bridge to Ollama |
| `start.cmd` | Windows one-click start |
| `assets/part-0.png` – `part-7.png` | Pixel-art sprites: the whole charger (0) and its seven parts |
| `assets/*-photo.webp` | Photos of the real parts: shell, board, plug, contacts, wires, indicator lights, back case |
| `assets/disassembly.webp` | Stop-motion frames of the teardown |
| `assets/charger.png`, `charging-bolt.png`, `flat-battery.png`, `earphone.png` | Pixel art for the charging scene |
| `assets/battery-reference.webp`, `earphone-reference.webp` | Reference photos used for the charging-scene drawings |
| `media/Project0_Universal_Charger.mp4` | 53-second demo video |
| `media/video_note.txt` | The ~100-word note that goes with the video |
| `docs/pictorial/Pictorial_Invisible_Costs_Project0.pdf` / `.docx` | The pictorial (two A3 landscape spreads): abstract, teardown, facts, translation, theory (Pietrusko, Rare Earthenware) and references |
| `docs/blogs/CT1_Week01.pdf` – `CT1_Week04.pdf` | My Creative Technologies 1 blog posts written during Project 0 |
| `docs/blogs/Ideas_Week08.pdf` | Ideas in Art and Technology blog on Robert Gerard Pietrusko's lecture, used in the pictorial |

## Research and honesty notes

The seven facts come from four sources: a 2017 life-cycle assessment of a mobile-phone charger (KSEE), the Global E-waste Monitor 2024, US EPA guidance on electronics materials and recycling, and the Hama Delta Ovum LCD manual. None of them measured this exact charger, so every card states what the figure does and does not apply to. Charge levels, light colours and timings in the charging scene are a designed simulation, not measurements.

## Credits and AI use

Concept, research choices, teardown, photographs, stop-motion and pixel art are my own. The interaction structure follows the course's *From Blender to Browser* tutorial; the code was rewritten for this object. I used Claude (Anthropic) to help write and debug the code and to edit the English text, because English is not my first language.
