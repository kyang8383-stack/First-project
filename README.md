# First-project
 dependency-free, fully local civilization simulator. Open `index.html` in a modern browser; no server, account, model, or network connection is required.
**A deterministic, fully local civilization simulator that runs in your browser.**

Epoch generates a world where autonomous civilizations settle territory, grow populations, trade, form alliances, wage wars, make peace, experience disasters, and sometimes collapse. The history is produced by interacting simulation rules—not a scripted storyline or an external AI service.

> No installation, account, API key, backend, or internet connection is required.

## Features

- Seeded world generation with reproducible outcomes
- Procedural terrain and territorial expansion
- Population, food, wealth, technology, military, and stability systems
- Per-civilization traits that influence behavior
- Bilateral opinions, trade routes, alliances, wars, and peace treaties
- Emergent world events and a chronological history log
- Interactive map with realm inspection, panning, and zooming
- Adjustable world size, volatility, and simulation speed
- Responsive interface for desktop and smaller screens

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

That is all. Epoch uses plain HTML, CSS, and JavaScript and has no dependencies or build step.

For a local HTTP server instead, run one of these commands from the project directory:

```bash
# Python
python -m http.server 8000

# Node.js
npx serve .
```

Then visit `http://localhost:8000` (Python) or the address printed by `serve`.

## How to play

- Enter a **world seed** or randomize it.
- Choose the number of **starting peoples** and the world's **volatility**.
- Select **Generate world** to create a new simulation.
- Use **Run**, **Pause**, or **Advance 1 year** to control time.
- Select a realm's capital to inspect its economy, traits, relations, and history.
- Drag the map to pan and use the mouse wheel to zoom.

The same seed and settings produce the same starting world and sequence of events.

## How the simulation works

Every simulated year, each living civilization:

1. Produces and consumes food.
2. Grows or loses population based on available resources.
3. Accumulates wealth, military power, and technology.
4. Expands into neighboring usable territory.
5. Adjusts its opinion of other civilizations.
6. Evaluates opportunities for trade, alliances, and conflict.
7. Reacts to wars and occasional world events.

The systems feed back into each other. War reduces population and stability; territory supports food production; trade increases wealth; cultural traits shift diplomatic and economic behavior. See [Simulation architecture](docs/SIMULATION.md) for the implementation details.
