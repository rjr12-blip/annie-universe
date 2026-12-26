<p align="center">
  <img src="assets/file_000000003ea892a7a85d52d23256ba88.png"
       alt="A joyful long-distance birthday surprise: a woman discovers a personal birthday website on her phone in a warm, flower-filled room."
       width="100%">
</p>

<p align="center">
  <img src="assets/readme/annie-universe-wordmark.svg" alt="Annie Universe — A little world, made with care" width="100%">
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/">
    <img src="https://img.shields.io/badge/OPEN_THE_EXPERIENCE-9B82D7?style=for-the-badge&labelColor=111426" alt="Open the Annie Universe experience">
  </a>
  &nbsp;
  <a href="#-getting-started">
    <img src="https://img.shields.io/badge/EXPLORE_THE_PROJECT-252A40?style=for-the-badge&labelColor=111426" alt="Explore the project documentation">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Structure-E66B4E?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Visual_system-729DE2?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Vanilla_JavaScript-Interactions-E5C65B?style=flat-square&logo=javascript&logoColor=171923" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/Canvas_API-Visual_effects-9B82D7?style=flat-square" alt="Canvas API">
  <img src="https://img.shields.io/badge/GitHub_Pages-Static_deployment-8C91A8?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

<p align="center">
  <em>A personal birthday experience built to make someone feel remembered — wherever they are.</em>
</p>

---

## The project

**Annie Universe** turns a birthday message into an interactive little world. A link is shared; the person receiving it opens a moonlit experience filled with personal words, a soundtrack, animated skies and small moments they can take part in.

The original idea came from a long-distance connection between **Bhutan and Bangladesh**. The project is designed to be adapted beyond that story: for a friend, sibling, partner or anyone who deserves a thoughtful surprise.

> *A thoughtful moment can travel farther than the person sending it.*

### At a glance

| | |
|:--|:--|
| **Project type** | Personal, interactive birthday website |
| **Built with** | HTML5, CSS3, Vanilla JavaScript and Canvas |
| **Architecture** | Single-page, single-file frontend |
| **Entry point** | `index.html` |
| **Backend required** | No |
| **Deployment model** | Static website hosting |
| **Primary design focus** | Mobile-first experience and atmospheric storytelling |

## The experience

The page is designed as a sequence of small, connected moments rather than a collection of unrelated effects.

| Moment | Experience |
|:--|:--|
| **The arrival** | A cinematic loading sequence introduces the atmosphere. |
| **The night sky** | Stars, constellations and shooting stars create a living backdrop. |
| **The personal message** | Dedicated story and birthday-message sections make the experience personal. |
| **The birthday cake** | Five interactive candles can be lit, blown out and relit. |
| **The wish** | A visitor can write a wish and send it into a visual celebration. |
| **The soundtrack** | Background music is available through an on-page control. |
| **The celebration** | Confetti, sparkles, petals, butterflies and fireworks add motion and delight. |
| **The return** | A replay interaction lets the visitor begin the journey again. |

The experience includes contextual prompts to help visitors discover the interactions. Motion-sensitive visitors are also considered through the browser's reduced-motion preference.

## Design direction

Annie Universe uses a restrained celestial visual language: deep midnight tones, soft rose, warm gold and lavender. Typography combines expressive serif lettering with a clean sans-serif interface. The visual effects support the story; they are not the story themselves.

The README follows the same principle: an editorial presentation with a clear information hierarchy, original project artwork and technical documentation that remains easy to scan.

## How the experience is put together

The website is intentionally lightweight. The browser renders the page, applies the embedded styles and runs the interaction logic. Canvas layers handle atmospheric effects, while ordinary HTML elements provide the content and controls.

```mermaid
flowchart TD
    A["Visitor receives the birthday link"] --> B["Opens index.html"]
    B --> C["Introduction and night-sky atmosphere"]
    C --> D["Personal story and birthday message"]
    D --> E["Interactive cake and candle moment"]
    E --> F["Write and send a wish"]
    F --> G["Music and celebration effects"]
    G --> H["Replay or leave with the memory"]

    classDef start fill:#20243a,stroke:#b9a7ee,color:#f5f1ff
    classDef moment fill:#171d31,stroke:#d7b5c5,color:#f5eff4
    classDef finish fill:#29233a,stroke:#e5c58f,color:#fff4df
    class A start
    class B,C,D,E,F,G moment
    class H finish
```

### Implementation overview

| Layer | Responsibility |
|:--|:--|
| **HTML** | Content, page sections, buttons, inputs and accessible labels |
| **CSS** | Responsive layout, typography, visual theme, transitions and motion |
| **JavaScript** | Page flow, music controls, candle states, wish interaction, replay and event handling |
| **Canvas API** | Stars, particles, fireworks and other atmospheric effects |
| **Audio asset** | The accompanying MP3 soundtrack, controlled by the visitor |

### Why keep it in one HTML file?

The core experience lives in a single `index.html`, with CSS and JavaScript kept inline. This keeps the project easy to open, inspect and customize without a framework, package manager, build step or backend service.

That is a deliberate trade-off: the project prioritizes portability and approachability over a more elaborate application structure.

## Technology

<p align="left">
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS and JavaScript" height="38">
</p>

- **HTML5** — semantic page structure and interactive controls.
- **CSS3** — responsive presentation, visual effects and animation.
- **Vanilla JavaScript** — application flow and interaction behavior without a framework.
- **Canvas API** — animated stars, particles and celebration effects.
- **Google Fonts** — Cormorant Garamond, Outfit and Great Vibes, with fallback fonts.
- **GitHub Pages** — static hosting.

## Getting started

No installation, dependencies or build command are required.

1. Clone or download this repository.
2. Keep `index.html` and `annie_tu_yun_hi_muskurana.mp3` in the same directory.
3. Open `index.html` in a modern browser.

To publish your own version, deploy the project folder through GitHub Pages or another static hosting provider.

## Personalize the experience

The project is intended to be adapted. Make the content your own before sharing it.

1. **Update the recipient.** Open `index.html` and replace the original recipient's name and personal references.
2. **Rewrite the story.** Adjust the birthday message and letter so they reflect your own relationship.
3. **Change the sender details.** Review sign-offs, locations and any references to the original version.
4. **Choose the soundtrack.** Add an audio file beside `index.html` and update the `MUSIC_FILE` value in the script. Use audio you have permission to distribute.
5. **Review every section.** Search the complete HTML file for the original names and personal details; some text may appear in more than one place.
6. **Test on a phone.** Check the introduction, scrolling, music control, candle interactions, wish input and replay.
7. **Publish and share.** Host the customized folder as a static site and send its link.

## Repository structure

```text
annie-universe/
├── assets/
│   ├── .gitkeep
│   ├── readme/
│   │   └── annie-universe-wordmark.svg
│   └── file_000000003ea892a7a85d52d23256ba88.png
├── index.html
├── annie_tu_yun_hi_muskurana.mp3
└── README.md
```

| File | Purpose |
|:--|:--|
| `index.html` | Complete website, including inline CSS and JavaScript |
| `annie_tu_yun_hi_muskurana.mp3` | Background soundtrack |
| `assets/file_000000003ea892a7a85d52d23256ba88.png` | Approved README cover artwork |
| `assets/readme/annie-universe-wordmark.svg` | Custom vector identity artwork for this README |
| `README.md` | Project overview and documentation |

## Browser and implementation notes

- A modern mobile or desktop browser is recommended.
- Browsers can restrict audio autoplay. Visitors can start playback using the on-page music control.
- Google Fonts are loaded online; fallback fonts are provided.
- The page responds to the browser's reduced-motion preference.
- The project does not require an account, application server or database.
- The wish interaction is a local visual effect; the typed wish is not submitted to a backend.

## Project principles

**Personal by design. Lightweight by choice. Built for the moment.**

Annie Universe is a small example of how front-end fundamentals can create an experience that feels personal. It combines familiar browser technologies with deliberate visual design, interaction and storytelling.

---

<p align="center">
  <strong>Not every gift needs a box.</strong><br>
  <em>Sometimes, all it takes is a link — and the feeling that someone remembered.</em>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/"><strong>ENTER ANNIE UNIVERSE&nbsp; ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/rjr12-blip/annie-universe"><strong>VIEW SOURCE</strong></a>
</p>

---

## License

No license has been added yet. Until a license is chosen, others should not assume they have permission to reuse, modify or redistribute this project.
