# Nurlan Aslanzade — personal portfolio

Personal portfolio and resume of Nurlan Aslanzade, a Computer Science student at ADA University, built for the course **SITE 1101: Principles of Information Systems** at ADA University.

- Live site: https://nurlanaslnzade.github.io/
- Repository: https://github.com/NurlanAslnzade/NurlanAslnzade.github.io

## Pages

| Page | File | Contents |
|---|---|---|
| Home | `index.html` | Introduction with a gradient-descent contour plot, "The path so far" (education timeline), "Selected work" (SITE 1101 Project 1 and two machine learning projects), a link to the resume game, and contact links. |
| About | `about.html` | Education timeline with scholarships and scores, and skills. |
| Projects | `projects.html` | SITE 1101 coursework and independent machine learning work (see below). |
| Resume | `resume-game.html` | Two views: **Conventional CV** (Summary, Education, Projects, Skills) with a "Print or save as PDF" button, and **Playable game**. `resume-game.html#game` opens the game view directly. |

### Projects page

SITE 1101 coursework (Team 41), each entry with a video:

- Team 41 Project 1: How does hardware works? Construction of NOT, AND, OR & XOR gates — NOT, AND, OR and XOR logic gates built from electronic components.
- Team 41 Project 2: Hour of Code (Hour of AI) — We went to Həbib Babayev School No. 1 in Oğuz and taught the students a lesson for Hour of Code (Hour of AI). We showed them BUG AI, told them about ADA University, and at the end gave them their certificates.
- Team 41 Project 3: EV3 Line Follower Robot — We wrote line-following code for a LEGO MINDSTORMS EV3 robot and tested it in the ADA lab. The robot calibrates its colour sensor on the black line and the surface, uses a PD controller to stay on the line in sharp turns, and turns through different angles to find the line again if it loses it.

Independent machine learning work: Sign Language Computer Vision, Loan Default Prediction, House Price Prediction, Data Analysis and Visualization.

## Features

- **Light and dark theme.** Light by default. A choice made with the theme button is stored in `localStorage` and applied by a small inline script in each page's `<head>` before the first paint, so a saved dark theme does not flash light first.
- **Page transitions.** Cross-document View Transitions (a short crossfade between pages, header kept still). This is progressive enhancement: it works in Chromium 126+ and Safari 18.2+ over http(s); other browsers navigate normally.
- **Reduced motion.** With `prefers-reduced-motion: reduce` there are no page transitions, scroll reveals or hover movement; colour changes stay.
- **Keyboard.** A "Skip to main content" link, a visible focus ring, and a mobile menu that moves focus into the menu when opened and back to its button on Escape.
- **Without JavaScript.** All text content is visible. The navigation links stay visible on small screens, the CV is shown, and controls that need JavaScript (theme button, CV/game switch, video Play buttons) are hidden. On the Projects page each video also has a "Watch on YouTube" link. The decorative contour plots are drawn by JavaScript and are left out. The game needs JavaScript and says so.
- **Videos load on request.** A YouTube player (youtube-nocookie.com) is only created after the Play button is pressed; before that the page shows the video thumbnail.
- **Printable CV.** `assets/css/print.css` prints only the conventional CV, whichever view is on screen.
- **Resume game.** A side-scrolling platformer in `game/`, shown inside the Resume page in an iframe that is created only when the game view opens. The player character, NURLAN, runs through four worlds — Heydar Aliyev Lyceum, ADA University, an AI & ML Lab and a stadium — collecting resume items, and the game ends with a penalty kick. All text in the game is taken from the site's pages (`game/src/content.js`). Controls: arrow keys or A/D to move, Space/W/Up to jump, E/Enter to interact, Escape/P to pause; on-screen touch buttons and a gamepad also work. Progress is kept in `localStorage`. Sound is synthesised in the browser and off by default. The game can also be opened on its own at `game/index.html`.

## Technology

- HTML, CSS and JavaScript (ES modules), no framework, no build step, no npm.
- Fonts: Bricolage Grotesque (headings) and Instrument Sans (body text), loaded from Google Fonts.
- Game: Phaser 3.90.0, vendored as a single file at `game/lib/phaser.min.js` (MIT licence).
- Hosting: GitHub Pages from the `main` branch; `.nojekyll` turns off the Jekyll build.

## Repository structure

Tracked files only; game asset folders are collapsed.

```text
NurlanAslnzade.github.io/
├── assets/
│   ├── css/
│   │   ├── pages/
│   │   │   ├── about.css
│   │   │   ├── home.css
│   │   │   ├── projects.css
│   │   │   └── resume.css
│   │   ├── components.css
│   │   ├── global.css
│   │   ├── motion.css
│   │   ├── print.css
│   │   ├── reset.css
│   │   ├── responsive.css
│   │   └── variables.css
│   ├── images/
│   │   └── favicon.svg
│   └── js/
│       ├── core/
│       │   ├── contour.js
│       │   ├── nav.js
│       │   └── theme.js
│       ├── main.js
│       └── resume.js
├── docs/
│   └── ai-chat-full.md
├── game/
│   ├── assets/
│   │   ├── fx/  (3 files)
│   │   ├── keeper/  (4 files)
│   │   ├── layers/  (11 files)
│   │   ├── props/  (16 files)
│   │   ├── character.json
│   │   └── character.webp
│   ├── lib/
│   │   ├── LICENSE-phaser.txt
│   │   └── phaser.min.js
│   ├── raw-assets/  (18 files)
│   ├── src/
│   │   ├── scenes/
│   │   │   ├── Boot.js
│   │   │   ├── Penalty.js
│   │   │   ├── Preload.js
│   │   │   ├── UI.js
│   │   │   ├── Victory.js
│   │   │   └── World.js
│   │   ├── audio.js
│   │   ├── config.js
│   │   ├── content.js
│   │   ├── hud.js
│   │   ├── input.js
│   │   ├── main.js
│   │   ├── particles.js
│   │   ├── stadium.js
│   │   ├── storage.js
│   │   └── view.js
│   ├── tools/
│   │   └── process.py
│   ├── game.css
│   └── index.html
├── .gitignore
├── .nojekyll
├── about.html
├── index.html
├── projects.html
├── README.md
└── resume-game.html
```

| Path | Role |
|---|---|
| `assets/css/variables.css` | Design tokens for the light and dark themes |
| `assets/css/components.css` | Buttons, chips, the photo slot and the blocks shared by the pages |
| `assets/css/motion.css` | Page transitions, scroll reveal, focus ring, reduced-motion rules |
| `assets/css/pages/*.css` | One stylesheet per page |
| `assets/js/core/theme.js`, `nav.js` | Theme button and mobile menu |
| `assets/js/core/contour.js` | Contour plots, scroll reveal and click-to-load videos |
| `assets/js/resume.js` | CV/game view switch, `#game` link and print button |
| `game/raw-assets/` | Source artwork for the game |
| `game/tools/process.py` | Turns `raw-assets/` into the files in `game/assets/` |

## Running locally

Serve the site over http rather than opening the files directly: the scripts are ES modules, which browsers such as Chrome do not load from `file://` pages, and page transitions only work over http(s).

```sh
python -m http.server 8000
```

Then open http://localhost:8000/. Any other static file server works too. Page transitions additionally need Chrome or Edge 126+ or Safari 18.2+.

To regenerate the game assets from `game/raw-assets/` (needs Python with Pillow, NumPy and SciPy):

```sh
python game/tools/process.py
```

## Development process and use of AI

- **Antigravity.** The first part of the project was planned and built with Google Antigravity. The full chat, Antigravity and then Claude Code, is in `docs/ai-chat-full.md`, built from the original transcripts. It replaces an earlier, partial export, which remains in the Git history.
- **Claude Code.** The work then continued with Claude Code in milestones, each following the same steps: a read-only audit, isolated prototypes, my approval, implementation, and verification (screenshots at several widths in both themes, console and interaction checks). The current design ("Contour"), the Projects entries and the code cleanup were done this way. From commit `ae2e616` on, commits were made with Claude Code and carry a `Co-Authored-By: Claude` line. The first commits were made before Claude Code was used.
- **Game.** The earlier resume game was removed and replaced by the current Phaser game, built with Claude Code (see the commits "chore: remove old Algorithm Odyssey game" and "feat(game): add new 2.5D resume game (Phaser) with asset pipeline"). I generated the game artwork with Google Nano Banana Pro; `game/tools/process.py` (Python with Pillow, NumPy and SciPy) removes the green backgrounds, builds the character sprite sheet and cuts the props.

## Credits and licences

- Fonts: Bricolage Grotesque and Instrument Sans, served by Google Fonts under the SIL Open Font License 1.1.
- Phaser 3.90.0 (https://phaser.io), MIT licence: see `game/lib/LICENSE-phaser.txt`.
- Project videos are hosted on YouTube.

## Known limitations

- The profile photo (`assets/images/profile.jpg`) has not been added yet; until it is, Home and About show initials, and the browser logs a 404 for that file.
