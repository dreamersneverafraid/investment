<div align="center">

# DNA Studios — Investment Advisor

**A personal investment planning tool with a real-time 3D hero.**
Tell it your age, budget, timeline and risk appetite. It builds a risk assessment, a portfolio allocation and ranked recommendations, and shows its reasoning at every step.

![React](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-r149-000000?logo=threedotjs&logoColor=white)
![Node](https://img.shields.io/badge/Node-%E2%89%A518-339933?logo=nodedotjs&logoColor=white)

Built by **Bhavya, Shobhit, Samaira and Aradhya**

</div>

<!-- Add a screenshot or GIF here, e.g.  ![Preview](docs/preview.png)  -->

> **Educational tool only.** Nothing here is financial advice, and it is not a substitute for a licensed adviser. All figures are estimates built on assumptions you can see and edit.

---

## Features

- **Risk assessment**: capacity scored from five weighted factors, then compared with your stated comfort. The plan is built for the *lower* of the two, and the UI tells you which one bound it.
- **Portfolio allocation** across cash, debt, gold and equity, with an asset-class mix per risk band.
- **Ranked recommendations** from a product catalogue, each with pros, cons and tax notes, plus side-by-side comparison.
- **Charts**: donut, projection, gauge and radar, all hand-drawn SVG with no chart library.
- **Eight calculators**: SIP, compound interest, FD, RD, lump sum, inflation, goal planning and retirement.
- **Transparent assumptions**: every rate is an editable value with an "as of" date, and the generated report prints exactly what it used.
- **Multi-country profiles**: India, US, UK, UAE, Singapore, or a generic setting.
- **Two switchable 3D worlds**: an original cherry-blossom dusk scene and a night-temple scene.
- **Private by default**: everything runs in the browser, with no account and no data leaving the page. The optional AI assistant is the only exception and is off unless you configure it.

---

## Quick start

```bash
git clone <your-repo-url>
cd dna-investment-advisor
npm install
npm run dev        # http://127.0.0.1:5173
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server on port 5173 |
| `npm run build` | Typecheck, then build to `dist/` |
| `npm run preview` | Serve the production build on port 4173 |

Requires **Node 18+**.

---

## How the engine works

**Risk capacity** is scored from five weighted factors:

| Factor | Weight |
| --- | --- |
| Time horizon | 30% |
| Monthly surplus | 20% |
| Existing safety buffer | 20% |
| Liquidity needs | 15% |
| Age and dependants | 15% |

**Three constraints can never be violated:**

1. The emergency buffer is carved out of the lump sum before anything is invested.
2. Allocations round *down*, so the total can never exceed your budget.
3. Equity is capped by horizon. Under two years it is forced to zero.

**Nothing is fetched live.** Rates are assumptions, not market data.

---

## Project structure

```
src/
  App.tsx                  homepage: hero, world switcher, team, footer
  Scene.tsx                the ThreeUI temple scene
  main.tsx                 entry point
  app.css                  design system and glass-style layer

  advisor/
    types.ts               profile, assumptions, product and asset-class types
    catalog.ts             investment product catalogue
    calculators.ts         pure maths: SIP, FD, RD, inflation, retirement
    engine.ts              risk scoring, allocation, recommendations, goals
    charts.tsx             SVG donut, projection, gauge, radar
    Calculators.tsx        the eight calculators
    Assistant.tsx          optional AI assistant
    Advisor.tsx            planner UI and report builder

  sakura/                  original cherry-blossom world (Three.js)
  shaders/                 vendored ThreeUI source (do not edit)

api/
  chat.js                  serverless route that holds the AI key (Vercel)

INTEGRATION.md             adding Gemini or another LLM, and a database
```

---

## Customising

| Want to change | Where |
| --- | --- |
| Team names, colours, roles | `TEAM` in `src/App.tsx` |
| Default rates and inflation | `DEFAULT_ASSUMPTIONS` in `src/advisor/types.ts` |
| Add or edit an investment product | `PRODUCTS` in `src/advisor/catalog.ts` |
| Asset-class mixes per risk band | `BASE_MIX` in `src/advisor/engine.ts` |
| Equity caps by horizon | `equityCap()` in `src/advisor/engine.ts` |
| Colours and the glass look | token block at the top of `src/app.css` |

Add a `role` to any member in `TEAM` and their card renders it automatically.

---

## AI assistant (optional)

The assistant calls a server route, `api/chat.js`, so the API key never reaches the browser.

**Deploy on Vercel**

1. Push this repo to GitHub.
2. On [vercel.com](https://vercel.com): **Add New → Project → import the repo**. The Vite preset is detected automatically.
3. Under **Settings → Environment Variables**, add `GEMINI_API_KEY` (and optionally `GEMINI_MODEL`), then redeploy.

**Run it locally**

```bash
cp .env.example .env     # then fill in GEMINI_API_KEY
```

Never commit `.env`. It is already in `.gitignore`.

**Where it works**

| Environment | Assistant |
| --- | --- |
| Vercel or Netlify with the key set | Uses your `/api/chat` route (Gemini) |
| GitHub Pages or a plain static host | Disabled; the rest of the app works normally |

GitHub Pages cannot run server routes, so the assistant is unavailable there. See [`INTEGRATION.md`](INTEGRATION.md) for swapping in OpenAI or Claude and for adding a database.

**Built-in safeguards in `api/chat.js`:** the safety rules live in a server-side system prompt, input length is capped, provider errors are never shown to the client, and there is a basic per-IP rate limit. The rate limiter is per-instance, so put a real one in front before going public.

---

## Notes and limits

- **`three` is pinned to 0.149.0.** The temple renderer uses `outputEncoding` and `THREE.sRGBEncoding`, both removed after r152. Upgrading will break it.
- The files under `src/shaders/` are vendored ThreeUI source and should not be edited. Only `temple-night` is part of this bundle; the other variant folders are placeholders.
- `src/sakura/` is original work written for this project.

---

## Contributing

Issues and pull requests are welcome. For larger changes, open an issue first. Please run `npm run build` before submitting, since it typechecks the whole project.

## License

<!-- Choose a license and add a LICENSE file, then update this line. -->
License not yet specified. Note that the vendored ThreeUI files under `src/shaders/` have their own terms.
