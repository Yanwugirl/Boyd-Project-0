# Universal Charger: Invisible Costs

**ARTD6232 Creative Technologies 1 · Project 0 · Jiaming Xu**

An interactive web piece about an ordinary object I took apart: an old universal battery charger (万能充). Each part opens to show one researched fact about the material, manufacturing, use or waste history that the object hides when it simply works.

- **Live page:** https://yanwugirl.github.io/Boyd-Project-0/charger.html
- **Demo video (53 s):** [media/Project0_Universal_Charger.mp4](media/Project0_Universal_Charger.mp4)
- 中文说明: [README.zh-CN.md](README.zh-CN.md)

## What you can do

1. **Opening.** A short pixel comic: a phone is at 1%, its charger is broken. Choose what could give the battery another chance. Only the universal charger works.
2. **Look inside.** Click a number (1 Shell, 2 Board, 3 Plug, 4 Contacts, 5 Wires, 6 Lights, 7 Back case). The part moves away and a card shows one fact, a photo of the real part, the source and the limits of that source. Press Esc or *Put it back together* to reassemble.
3. **See the real object come apart.** A stop-motion film made from my own teardown photos.
4. **A little more charge.** Clip in a flat battery, a small battery or rechargeable earphones, plug in, watch the red lights turn green, unplug and use the battery elsewhere.
5. **Ask the charger (local only).** With Ollama running, a small local model (gemma3:1b) answers in the charger's voice, using only the fact on the card. The answer is labelled *AI-generated reflection* so it stays separate from the sourced facts.

## How it works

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

## Research and honesty notes

The seven facts come from four sources: a 2017 life-cycle assessment of a mobile-phone charger (KSEE), the Global E-waste Monitor 2024, US EPA guidance on electronics materials and recycling, and the Hama Delta Ovum LCD manual. None of them measured this exact charger, so every card states what the figure does and does not apply to. Charge levels, light colours and timings in the charging scene are a designed simulation, not measurements.

## Credits and AI use

Concept, research choices, teardown, photographs, stop-motion and pixel art are my own. The interaction structure follows the course's *From Blender to Browser* tutorial; the code was rewritten for this object. I used Claude (Anthropic) to help write and debug the code and to edit the English text, because English is not my first language.
