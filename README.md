# EdTech Solutions - Web Solutions Studio

A high-converting, modern web solutions studio landing page engineered for performance, conversion, and visual craft. Built with vanilla web standards, featuring an interactive mini-games engine, lead routing, and search engine optimization.

[Official website](https://edtechsolutions.vercel.app/)

---

## Features

- **Modern Dark-Mode Aesthetics**: Tailored design tokens, glassmorphism cards, fluid typography, and micro-interactions.
- **In-Browser Mini-Games Engine**: Four fully interactive games built in pure JavaScript with zero dependencies:
  - **Snake Arcade**: Classic snake with arrow keys, WASD, and virtual mobile D-Pad.
  - **Memory Match**: Card matching with score tracking.
  - **Typing Speed Test**: 60-second WPM and accuracy test.
  - **2048 Puzzle**: Number puzzle with keyboard arrows and mobile swipe/D-Pad.
- **Live Lead Capture**: 3-tier secure contact form with client sanitization, honeypot bot trap, speed heuristic, FormSubmit AJAX routing, and automatic offline mailto fallback.
- **Performance & CLS Elimination**: Explicit image dimensions, asynchronous decoding, and Google Font preconnect hints for sub-second rendering.
- **SEO & Social Sharing**: Complete OpenGraph, Twitter Card meta tags, `robots.txt`, and `sitemap.xml`.
- **WCAG 2.1 AA Accessibility**: Hidden keyboard "Skip to main content" link, `aria-required` inputs, and `aria-hidden` decorative SVGs.
- **Production Hardened**: Vercel configuration (`vercel.json`) with clean URLs and strict security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`).

---

## Tech Stack

- **Markup**: Semantic HTML5
- **Styling**: Vanilla CSS3 (Custom design system & tokens)
- **Scripting**: Modern JavaScript (ES6+)
- **Form Delivery**: FormSubmit AJAX
- **Hosting / Deployment**: Vercel

---

## Project Structure

```
├── 404.html             # Custom branded error page
├── favicon.svg          # Studio monogram brand favicon
├── images/              # Client work showcases & brand assets
├── index.html           # Main landing page & games showcase
├── main.js              # Interactive logic, games engine & contact handler
├── projects.js          # Dynamic project dataset
├── README.md            # Project documentation
├── robots.txt           # Search engine crawling rules
├── sitemap.xml          # Search engine URL roadmap
├── style.css            # Core design system & responsive styling
└── vercel.json          # Clean URLs & production security headers
```

---

## Author

**Victory Edwin**  
- Portfolio: [victory-edwin.vercel.app](https://victory-edwin.vercel.app)  
- GitHub: [@VictoryEddie](https://github.com/VictoryEddie)
