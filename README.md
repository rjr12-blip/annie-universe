<p align="center">
  <img src="assets/file_000000003ea892a7a85d52d23256ba88.png" alt="A joyful long-distance birthday surprise: someone opens a personal birthday website on her phone and feels special" width="100%">
</p>

<h1 align="center">🌙 Annie Universe</h1>

<p align="center">
  <strong>A little universe, made for someone who deserves to feel unforgettable.</strong>
</p>

<p align="center">
  <em>One link sent across the distance. One beautiful surprise. One smile that makes it all worthwhile.</em>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/">
    <img src="https://img.shields.io/badge/✦_ENTER_ANNIE_UNIVERSE-9B78E8?style=for-the-badge&labelColor=171923" alt="Open the live experience">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Structure-EA6B43?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Visuals-6C9CEB?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Interactions-E9C94A?style=flat-square&logo=javascript&logoColor=171923" alt="JavaScript">
  <img src="https://img.shields.io/badge/GitHub_Pages-Deployment-8B8B9A?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
</p>

---

## ✨ A birthday surprise, made personal

**Annie Universe** is an interactive birthday experience built around a simple idea: distance should not stop someone from making another person feel special.

Instead of sending only a birthday text, the creator shares a personal link. When it opens, a quiet night sky, thoughtful words, music, gentle motion, and little interactive moments turn that link into a gift.

It was created as a long-distance surprise inspired by the connection between **Bhutan and Bangladesh**. The project is personal in origin, but its idea is open to anyone who wants to make a friend, sibling, partner, or loved one smile.

> *A small corner of the internet. A thoughtful gesture. A moment that belongs to someone.*

<p align="center">
  <strong>Made with care, across distance, under the same sky. 🌙</strong>
</p>

## 💫 Inside the experience

| Moment | What the visitor discovers |
| --- | --- |
| **The arrival** | A cinematic moonlit introduction that gently welcomes the visitor. |
| **The night sky** | A celestial atmosphere with a glowing moon, stars, shooting stars, constellations, and delicate animated details. |
| **The story** | Personal sections that give the surprise its meaning and context. |
| **The birthday letter** | A heartfelt message written for the person being celebrated. |
| **The birthday cake** | Five interactive candles to light, make a wish, blow out, and relight. |
| **A wish to the stars** | A visitor can write a wish and trigger a visual celebration. |
| **The soundtrack** | Optional background music with an on-page control. |
| **The little details** | Confetti, sparkles, floating petals, emoji bursts, hints, and a replay action. |

The layout is responsive and designed with phone screens in mind. It also respects the device's reduced-motion preference.

## 🪄 Built simply. Designed with feeling.

This project uses the browser's native technologies—no framework, build pipeline, backend, or database is required.

| Technology | Purpose |
| --- | --- |
| **HTML5** | Semantic page structure and content |
| **CSS3** | Responsive layout, visual styling, typography, transitions, and animation |
| **Vanilla JavaScript** | User interactions, timing, music controls, and experience logic |
| **HTML Canvas API** | Animated stars, particles, fireworks, butterflies, and shooting-star effects |
| **Google Fonts** | Cormorant Garamond, Outfit, and Great Vibes |

The HTML, CSS, and JavaScript are intentionally kept together in one main document. This keeps the project lightweight and straightforward to personalize and host as a static website.

## 🧭 How the experience flows

```mermaid
flowchart TD
    A["A link is shared"] --> B["Visitor opens the website"]
    B --> C["Moonlit introduction"]
    C --> D["Personal story and birthday message"]
    D --> E["Interactive cake and wish"]
    E --> F["Music and celebration effects"]
    F --> G["A moment to remember"]
```

The browser loads `index.html`. Its embedded CSS creates the visual experience, while its JavaScript initializes the interactions and visual effects. The audio file is loaded locally by the browser when the visitor chooses to play the music.

There is no server-side processing. The wish interaction is a local visual effect; typed wishes are not sent to a server.

## 🎁 Make it your own

Annie Universe can become a birthday gift for someone in your life.

1. **Personalize the words.** Open `index.html` and replace the recipient's name and existing messages.
2. **Make the story yours.** Rewrite the personal story and birthday letter to reflect your own connection.
3. **Update the sign-off.** Change the sender's name, location, and any original-version references.
4. **Choose your soundtrack.** Add an audio file beside `index.html` and update the `MUSIC_FILE` value in the script. Use music you have permission to share.
5. **Preview on mobile.** Test the introduction, music control, candle interactions, wish input, and replay action on a phone.
6. **Share your surprise.** Publish the folder as a static website and send its link to the person you're celebrating.

**Before publishing:** search the full HTML file for the original recipient and sender details. Personal text can appear in multiple places, so review the entire page to avoid leaving anything from the original version behind.

## 🚀 Run it locally

No installation or build step is needed.

1. Download or clone this repository.
2. Keep `index.html` and `annie_tu_yun_hi_muskurana.mp3` in the same folder.
3. Open `index.html` in a modern browser.

For public sharing, deploy the repository with GitHub Pages or another static hosting provider.

## 📁 Project structure

```text
annie-universe/
├── assets/
│   └── file_000000003ea892a7a85d52d23256ba88.png
├── index.html
├── annie_tu_yun_hi_muskurana.mp3
└── README.md
```

- `index.html` — the complete birthday experience, including inline CSS and JavaScript.
- `annie_tu_yun_hi_muskurana.mp3` — the optional background soundtrack.
- `assets/` — the README cover artwork.

## 📱 A few practical notes

- A modern mobile or desktop browser is recommended.
- Browsers may block automatic audio playback; visitors can start the music using the on-page control.
- Google Fonts are loaded online. Fallback fonts are provided if they cannot be reached.
- Reduced-motion preferences are respected for visitors who request less animation.
- The website does not require an account, collect visitor data, or send typed wishes to a server.

---

<p align="center">
  <strong>Not every gift needs a box.</strong><br>
  <em>Sometimes, all it takes is a link—and the feeling that someone remembered.</em>
</p>

<p align="center">
  <a href="https://rjr12-blip.github.io/annie-universe/">Visit Annie Universe ↗</a>
</p>

---

## 📄 License

No license has been added yet. If you want others to reuse, modify, and redistribute this project, add an appropriate open-source license before describing it as openly licensed.
