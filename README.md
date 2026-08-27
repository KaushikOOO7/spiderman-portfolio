# 🕷️ Spider-Man 3D Portfolio

An immersive, fully interactive **3D portfolio website** for Spider-Man (Peter Parker) — built with **Three.js** and vanilla JavaScript. A living New York City skyline runs behind every section while Spidey swings on his web, and the camera cinematically flies to a new angle as you scroll through each part of the portfolio.

> 🔗 **Live Demo:** https://<your-username>.github.io/spiderman-portfolio/

---

## ✨ Features

### 🎬 3D World (Three.js)
- 🌃 Procedurally generated night-time **New York City** — glowing windows, blinking rooftop beacons, atmospheric fog
- 🕸️ Stylized **Spider-Man figure** (custom canvas-drawn web-suit texture) performing a realistic **pendulum web-swing**
- 🎥 **Scroll-driven cinematic camera** — each portfolio section gets its own dramatic camera angle
- 🌌 Starry sky, glowing moon, floating dust particles, dynamic lighting
- 💥 Easter egg: press **T** anywhere → Spidey shoots a web at a random building!

### 📄 Portfolio Sections
| Section | Contents |
|---|---|
| 🦸 **Hero** | Animated stat counters, CTA buttons |
| 👤 **About Me** | Bio, emblem card, badges, quick facts, Uncle Ben quote |
| 💪 **Powers & Skills** | Animated skill bars + tech-stack & achievement chips |
| 🕸️ **Featured Missions** | 8 project cards with working category filters & difficulty ratings |
| 🧭 **Journey** | Alternating experience timeline (1962 → today) |
| 💬 **Voices** | Testimonials from MJ, Aunt May, Tony Stark… and J. Jonah Jameson ⭐ |
| 📡 **Contact** | Info cards + "Spider-Signal" form with toast notifications |

### 🛠️ Site Engineering
- Sticky nav with active-section highlighting + mobile hamburger menu
- Scroll progress bar, reveal-on-scroll animations (IntersectionObserver)
- Fully responsive design, custom scrollbar, comic-style typography (Bangers + Rajdhani)

---

## 🚀 Run Locally

No build step needed — it's a single self-contained HTML file:

```bash
git clone https://github.com/<your-username>/spiderman-portfolio.git
cd spiderman-portfolio
# just open index.html in your browser, or serve it:
npx serve .
```

> ℹ️ Internet connection required on first load (Three.js + Google Fonts load from CDN).

## 🧰 Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

- **Three.js r128** — 3D rendering, procedural city generation, animation loop
- **Vanilla JS** — scroll-driven camera keyframes, IntersectionObserver reveals, counters, filters
- **CSS3** — glassmorphism, grid/flex layouts, keyframe animations, responsive breakpoints

---

*"With great power comes great responsibility."* 🕷️