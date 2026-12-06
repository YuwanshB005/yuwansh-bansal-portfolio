# Yuwansh Bansal · Portfolio

**Live:** https://yuwansh-bansal-portfolio.vercel.app

My personal site, built as a short car ride. Scroll (or use ← →) and the car drives through eight stops:

1. **Hello**: who I am
2. **The engineer**: my Uber internship and the Supplier Portal → Fleet Hub migration
3. **The competitor**: Codeforces, CodeChef, hackathons
4. **The builder**: [StoreHUBX](https://github.com/YuwanshB005/StoreHUBX), with a demo video
5. **Still building**: [Jansunwai](https://github.com/YuwanshB005/jansunwAI), with a demo video
6. **The student**: IIIT Lucknow, B.Tech CSE
7. **The route**: timeline, 2023 → 2027
8. **Let's talk**: contact

On phones and short screens the ride turns into a normal vertical page.

## Built with

- One hand-written `index.html` (HTML, CSS, vanilla JS), with no build step
- [GSAP](https://gsap.com) with ScrollTrigger and Draggable for the horizontal ride, reveals and draggable stickers
- [canvas-confetti](https://github.com/catdad/canvas-confetti) for the finish line
- Fonts: Schibsted Grotesk, Instrument Serif, Onest, DM Mono (Google Fonts)

## Run locally

```bash
python3 -m http.server 4322
```

Then open http://localhost:4322.

## Deploy

Hosted on Vercel as a static site. Every push to `main` deploys to production.
