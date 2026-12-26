# Annie Universe 🌙

<p align="center">
  <strong>A little corner of the internet, made to help someone feel special.</strong>
</p>

<p align="center">
  <em>One thoughtful link. One unexpected surprise. One very happy smile.</em>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/"><strong>↗ OPEN THE LIVE ANNIE UNIVERSE EXPERIENCE</strong></a>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/">
    <img src="https://img.shields.io/badge/OPEN_LIVE_EXPERIENCE-9b78e8?style=for-the-badge&logo=githubpages&logoColor=white" alt="Open the live Annie Universe website">
  </a>
  <img src="https://img.shields.io/badge/HTML5-CSS3-JavaScript-171923?style=for-the-badge" alt="Built with HTML, CSS and JavaScript">
  <img src="https://img.shields.io/badge/HOSTED-GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Hosted on GitHub Pages">
</p>

<p align="center">
  **Live website:** [rjr12-blip.github.io/annie-universe](https://rjr12-blip.github.io/annie-universe/)
</p>

---

## 💗 About the project

**Annie Universe** is a mobile-friendly, interactive birthday experience created as a personal gift for someone living far away. Instead of sending only a conventional birthday message, the creator shares a link to a small, carefully designed website that turns the moment into something memorable.

The experience combines a calm night-sky atmosphere, heartfelt messages, music, gentle animations, and a birthday cake with candles the visitor can interact with. Its purpose is simple: use the web to make someone feel remembered, appreciated, and special—even across distance.

Although this version was made for one person, the idea can be adapted into a birthday surprise for a friend, sibling, partner, or anyone who deserves a thoughtful celebration.

## ✨ The experience

- **A cinematic introduction** — a moonlit loading sequence with a short, story-like set of messages.
- **A celestial visual world** — a dark night-sky palette, glowing moon, stars, shooting stars, drifting constellations, and delicate butterflies.
- **A personal story** — sections that share the meaning behind the connection and the birthday surprise.
- **A heartfelt birthday letter** — warm wishes and a personal closing message.
- **Interactive birthday cake** — light five candles, make a wish, blow them out, and relight them.
- **Send a wish to the stars** — visitors can type a short wish and trigger a visual celebration.
- **Music controls** — optional background music with an on-page control.
- **Small celebratory details** — confetti, sparkles, floating petals, emoji bursts, contextual hints, and a replay action.
- **Responsive layout** — designed to work on phone screens as well as larger displays.
- **Motion accessibility** — respects the device's reduced-motion preference for visitors who request less animation.

## 🛠️ Built with

| Technology | Role |
| --- | --- |
| HTML5 | Page structure and content |
| CSS3 | Layout, responsive styling, typography, transitions, and visual effects |
| Vanilla JavaScript | Interactions, animation timing, canvas effects, music controls, and visitor guidance |
| HTML Canvas API | Stars, particles, fireworks, butterflies, and shooting-star effects |
| Google Fonts | Cormorant Garamond, Outfit, and Great Vibes |

This is a **front-end-only project**. It does not require a framework, backend server, database, account system, or build step. The styling and JavaScript are kept inside the HTML document so the experience can be hosted as a simple static website.

## 🧩 How it works

The browser loads the HTML document, which contains the page content, styles, and scripts. CSS creates the visual system and responsive layout. JavaScript then connects the interactive elements and runs the decorative effects.

```mermaid
flowchart TD
    A[Visitor opens the shared link] --> B[HTML document loads]
    B --> C[CSS builds the responsive birthday experience]
    B --> D[JavaScript initializes interactions and effects]
    D --> E[Intro and night-sky animations]
    E --> F[Personal story and birthday message]
    F --> G[Interactive cake and wish input]
    G --> H[Music, celebration effects, and replay]
```

There is no server-side processing: the interactions run in the visitor's browser. The music file is stored alongside the HTML document and loaded by the browser when requested.

## 📁 Project structure

```text
annie-universe/
├── README.md
├── index.html
└── annie_tu_yun_hi_muskurana.mp3
```

The main experience lives in `index.html` as one self-contained document, with its CSS and JavaScript inline. The approved cinematic cover artwork is being prepared for `assets/annie-universe-cover.png`; the repository will use the original approved image rather than a substitute.

## 🎁 Make it your own

You can adapt this project into a birthday gift for someone in your life.

1. **Start with the message.** Open the HTML file and search for the recipient's name and the existing personal messages. Replace them with your own words.
2. **Tell your story.** Rewrite the story and letter sections so they reflect your own connection. Keep only details you are comfortable sharing.
3. **Personalize the ending.** Change the sender's name, location, sign-off, and any references that belong to the original version.
4. **Choose your music.** Add your own audio file beside the HTML document and update the `MUSIC_FILE` value in the script to match its filename. Make sure you have permission to use the audio.
5. **Preview on a phone.** Test the full experience on a mobile browser, including the music control, candle interactions, wish input, and replay button.
6. **Publish and share.** Host the files on GitHub Pages or another static hosting service, then send the resulting link to the person you are celebrating.

**Tip:** Search the HTML for the current recipient and sender names before publishing. Personal text appears in more than one section, so check the entire page to avoid leaving details from the original version behind.

## 🚀 Run locally

No installation or build tools are required.

1. Download or clone this repository.
2. Keep `index.html` and the MP3 in the same folder.
3. Open `index.html` in a modern browser.

For public sharing, publish the project as a static site. GitHub Pages can host it directly from a repository branch.

## 📱 Compatibility and notes

- Built with mobile use in mind; a modern browser is recommended.
- Background audio may require a visitor to tap the music control because browsers commonly restrict autoplay.
- Google Fonts are loaded from Google's font servers, so the selected typefaces require an internet connection. System fallback fonts remain available.
- Decorative motion is reduced when the visitor's operating system or browser requests reduced motion.
- This project does not collect visitor data or submit typed wishes to a server. The wish interaction is a local visual effect in the browser.

## ❤️ The idea behind it

A website does not need to be huge to mean something. Sometimes a small, personal experience—made with patience and shared at the right moment—is enough to make someone smile.

**Made with care, across distance, under the same sky.** 🌙

---

## 📄 License

No license has been added yet. If you want others to reuse, modify, and redistribute this project, choose and add an appropriate open-source license before presenting it as openly licensed.
