# Premanand Gawali — Portfolio

Source code for my personal portfolio website.

**Live:** [premanand.vercel.app](https://premanand.vercel.app)

[![CI](https://github.com/Premanand-aiml/premanand-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Premanand-aiml/premanand-portfolio/actions/workflows/ci.yml)

![Portfolio preview](public/images/preview.png)

## Stack

- **React 18** + **TypeScript** + **Vite**
- **Three.js** via `@react-three/fiber`, `@react-three/drei`, and `@react-three/postprocessing` for the interactive 3D hero character
- **GSAP** (`gsap`, `@gsap/react`) with `ScrollTrigger`, `ScrollSmoother`, and `SplitText` imports for scroll and text animations
- `react-icons`, `react-fast-marquee`, and `@vercel/analytics`

## Local development

Requires Node.js 18+ (developed and built on Node 24).

```bash
npm install
npm run dev       # start the Vite dev server
npm run build     # production build to dist/
npm run preview   # preview the production build
npm run lint      # ESLint
```

Project content lives in [`src/components/Work.tsx`](src/components/Work.tsx); the 3D character and scroll animations are under `src/components/` and `public/models/`.

## GSAP plugin note

The UI imports GSAP's `ScrollSmoother` and `SplitText` plugins, and `package.json` also includes the `gsap-trial` package. Before reusing this template commercially, check [GSAP's licensing terms](https://gsap.com/docs/v3/Installation/) and make sure any Club-only or trial plugins are covered by an appropriate license.

## License

Open source under the [MIT License](LICENSE).
