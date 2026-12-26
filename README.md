<p align="center">
  <img src="https://raw.githubusercontent.com/rjr12-blip/annie-universe/main/assets/file_000000003ea892a7a85d52d23256ba88.png"
       alt="A woman discovers a personal birthday surprise on her phone in a warm, flower-filled room."
       width="100%">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/rjr12-blip/annie-universe/main/assets/readme/annie-universe-wordmark.svg" alt="Annie Universe — A little world, made with care" width="100%">
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/"><img src="https://img.shields.io/badge/VIEW_THE_LIVE_WEBSITE-9B82D7?style=for-the-badge&labelColor=101528" alt="View the live Annie Universe website"></a>
  &nbsp;
  <a href="#getting-started"><img src="https://img.shields.io/badge/GETTING_STARTED-29243B?style=for-the-badge&labelColor=101528" alt="Getting started"></a>
  &nbsp;
  <a href="#inside-the-build"><img src="https://img.shields.io/badge/INSIDE_THE_BUILD-BA91A9?style=for-the-badge&labelColor=101528" alt="Inside the build"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Structure-E66B4E?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Visual_system-729DE2?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Interactions-E5C65B?style=flat-square&logo=javascript&logoColor=171923" alt="JavaScript">
  <img src="https://img.shields.io/badge/Canvas_API-Effects-9B82D7?style=flat-square" alt="Canvas API">
  <img src="https://img.shields.io/badge/No_framework-Vanilla-8F9AB5?style=flat-square" alt="No framework">
  <img src="https://img.shields.io/badge/Static_hosting-GitHub_Pages-8C91A8?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

<p align="center">
  <em>One link. A thousand little details. A birthday surprise that travels farther than distance.</em>
</p>

<p align="center">
  <strong>Want to see the actual website?</strong><br>
  <a href="https://rjr12-blip.github.io/annie-universe/"><strong>Open the live Annie Universe demo ↗</strong></a>
</p>

---

<p align="center">
  <a href="#the-idea">THE IDEA</a> &nbsp;·&nbsp;
  <a href="#the-experience">THE EXPERIENCE</a> &nbsp;·&nbsp;
  <a href="#inside-the-build">THE BUILD</a> &nbsp;·&nbsp;
  <a href="#make-it-yours">MAKE IT YOURS</a>
</p>

## The idea

**Annie Universe** turns a birthday message into a small, interactive world. Someone shares a link; the person receiving it opens a moonlit experience filled with personal words, a soundtrack, animated skies and little moments they can take part in.

The original inspiration is a long-distance connection between **Bhutan and Bangladesh**. The project can be personalized for someone else, too — a friend, sibling, partner or anyone who deserves to feel remembered.

> *A thoughtful moment can travel farther than the person sending it.*

<table>
  <tr>
    <td width="33%" align="center"><strong>✦ PERSONAL</strong><br><sub>Made around a real message and a real person.</sub></td>
    <td width="34%" align="center"><strong>☾ IMMERSIVE</strong><br><sub>A night-sky atmosphere with interactive moments.</sub></td>
    <td width="33%" align="center"><strong>⌘ LIGHTWEIGHT</strong><br><sub>A single-file frontend with no app backend.</sub></td>
  </tr>
</table>

## The experience

The experience is designed as a sequence, not a pile of effects. Each moment leads naturally into the next. The diagram below maps the eight moments visitors move through on the **live, working website**.

<p align="center">
  <img src="https://raw.githubusercontent.com/rjr12-blip/annie-universe/main/assets/readme/experience-journey.svg" alt="An illustrated eight-step journey through Annie Universe: arrival, night sky, personal story, birthday message, candle moment, wish, sound and light, and the memory." width="100%">
</p>

### The details that make the moment

| ✧ Moment | What happens |
|:--|:--|
| **The arrival** | A cinematic loading sequence introduces the atmosphere. |
| **The night sky** | Animated stars, constellations and shooting stars create a living backdrop. |
| **The personal story** | Dedicated story and birthday-message sections make the experience personal. |
| **The birthday cake** | Five interactive candles can be lit, blown out and relit. |
| **The wish** | A visitor can write a wish and send it into a visual celebration. |
| **The soundtrack** | Background music is available through an on-page control. |
| **The celebration** | Confetti, sparkles, petals, butterflies and fireworks add motion and delight. |
| **The return** | A replay interaction lets the visitor begin the journey again. |

The page includes contextual prompts to help visitors discover interactions. It also responds to the browser's reduced-motion preference.

## Art direction

Annie Universe uses a restrained celestial palette: **midnight blue, soft rose, warm gold and lavender**. Expressive serif typography gives the story its character; a clean sans-serif keeps controls and supporting text readable.

The visual effects are there to support the emotion, not compete with it. The same principle guides this README: strong hierarchy, purposeful artwork, clear technical explanations and enough breathing room to make everything easy to scan.

<p align="center">
  <img src="assets/readme/annie-universe-wordmark.svg" alt="Annie Universe celestial identity artwork" width="88%">
</p>

## Inside the build

The website is intentionally lightweight. The browser renders the page, applies the embedded styles and runs the interaction logic. Canvas layers handle atmospheric effects, while ordinary HTML elements provide the content and controls.

<p align="center">
  <img src="https://raw.githubusercontent.com/rjr12-blip/annie-universe/main/assets/readme/frontend-architecture.svg" alt="Frontend architecture: one index.html contains HTML, CSS and JavaScript; JavaScript coordinates Canvas effects, audio playback and DOM interactions inside the browser. Static hosting serves the files without an application backend or database." width="100%">
</p>

### The implementation, layer by layer

| Layer | Responsibility |
|:--|:--|
| **HTML5** | Content, page sections, buttons, inputs and accessible labels |
| **CSS3** | Responsive layout, typography, visual theme, transitions and motion |
| **Vanilla JavaScript** | Page flow, music controls, candle states, wish interaction, replay and event handling |
| **Canvas API** | Stars, particles, fireworks and atmospheric effects |
| **Audio asset** | The accompanying MP3 soundtrack, controlled by the visitor |
| **GitHub Pages** | Static hosting for the website |

### The experience flow

```mermaid
flowchart LR
    A["Open the link"] --> B["Enter the night sky"]
    B --> C["Discover the story"]
    C --> D["Celebrate the birthday"]
    D --> E["Light the candles"]
    E --> F["Make a wish"]
    F --> G["Enjoy the finale"]
    G --> H["Replay the moment"]
    classDef first fill:#24223b,stroke:#b9a7ee,color:#fff
    classDef last fill:#30253b,stroke:#e8c99a,color:#fff
    class A first
    class H last
```

### Why a single HTML file?

The complete frontend lives in `index.html`, with CSS and JavaScript kept inline. That keeps the project easy to open, inspect and customize without a framework, package manager, build step or backend service.

It is a deliberate trade-off: portability and approachability matter more here than a complex application structure.

## Technology

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS and JavaScript technologies" height="52">
</p>

| Technology | How it is used |
|:--|:--|
| **HTML5** | Semantic page structure and interactive controls |
| **CSS3** | Responsive presentation, visual effects and animation |
| **Vanilla JavaScript** | Interaction behavior without a framework |
| **Canvas API** | Animated stars, particles and celebration effects |
| **Google Fonts** | Cormorant Garamond, Outfit and Great Vibes, with fallbacks |
| **GitHub Pages** | Static deployment |

## Getting started

No installation, dependencies or build command are required.

1. Clone or download this repository.
2. Keep `index.html` and `annie_tu_yun_hi_muskurana.mp3` in the same directory.
3. Open `index.html` in a modern browser.

To publish your own version, deploy the project folder through GitHub Pages or another static hosting provider.

## Make it yours

Annie Universe is intended to be adapted. Before sharing your version, replace the original personal details and make the story your own.

1. **Update the recipient.** Open `index.html` and replace the original recipient's name and personal references.
2. **Rewrite the story.** Adjust the birthday message and letter to reflect your own relationship.
3. **Change the sender details.** Review sign-offs, locations and references to the original version.
4. **Choose your soundtrack.** Add an audio file beside `index.html` and update the `MUSIC_FILE` value in the script. Use audio you have permission to distribute.
5. **Review the whole file.** Search for original names and personal details; some may appear in more than one place.
6. **Test on a phone.** Check the introduction, scrolling, music control, candle interactions, wish input and replay.
7. **Publish and share.** Host the customized folder as a static site and send its link.

## Repository structure

```text
annie-universe/
├── assets/
│   ├── .gitkeep
│   ├── readme/
│   │   ├── annie-universe-wordmark.svg
│   │   ├── experience-journey.svg
│   │   └── frontend-architecture.svg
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
| `assets/readme/annie-universe-wordmark.svg` | Original celestial wordmark |
| `assets/readme/experience-journey.svg` | Illustrated visitor journey |
| `assets/readme/frontend-architecture.svg` | Frontend architecture illustration |
| `README.md` | Project overview and documentation |

## Browser notes

- A modern mobile or desktop browser is recommended.
- Browsers can restrict audio autoplay. Visitors can start playback using the on-page music control.
- Google Fonts are loaded online; fallback fonts are provided.
- The page responds to the browser's reduced-motion preference.
- The project does not require an account, application server or database.
- The wish interaction is a local visual effect; the typed wish is not submitted to a backend.

---

<p align="center">
  <sub>MADE WITH CARE · BUILT WITH THE WEB · SHARED ACROSS DISTANCE</sub>
</p>

<p align="center">
  <strong>Not every gift needs a box.</strong><br>
  <em>Sometimes, all it takes is a link — and the feeling that someone remembered.</em>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/"><strong>VIEW THE LIVE WEBSITE ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/rjr12-blip/annie-universe"><strong>EXPLORE THE SOURCE</strong></a>
</p>

---

## License

No license has been added yet. Until a license is chosen, others should not assume they have permission to reuse, modify or redistribute this project.
