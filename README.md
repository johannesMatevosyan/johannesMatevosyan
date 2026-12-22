# Hi, I'm Hovhannes (Johannes) Matevosyan 👋

**Senior Full-Stack Engineer · 10+ years · Angular, React & NestJS · now building Web3 frontend infrastructure**

I build production-grade frontend systems — from enterprise fintech platforms to blockchain-native dApps — and I'm currently focused on Web3: wallet integration, transaction safety, on-chain data, and the UX problems that are specific to decentralized systems.

---

## 🔭 Currently building — DeFi Lens

A production-grade Web3 DeFi portfolio dashboard: wallet connection, SIWE authentication, on-chain portfolio tracking, and a full transaction-safety layer (simulate → sign → confirm) built to be correct, not just functional.

![Live Demo](https://img.shields.io/badge/Live-defi--lens--blue.vercel.app-3ecf8e?style=flat-square)
![Stack](https://img.shields.io/badge/wagmi%20%7C%20viem%20%7C%20Next.js-black?style=flat-square)

- **Stack:** Next.js App Router · wagmi v2 · viem · RainbowKit · TanStack Query · Zustand · SIWE + iron-session · The Graph · Tailwind CSS
- **Live:** [defi-lens-blue.vercel.app](https://defi-lens-blue.vercel.app)
- **Code:** [github.com/johannesMatevosyan/defi-lens](https://github.com/johannesMatevosyan/defi-lens)

**What makes it more than a demo:** every contract write is run through `simulateContract` before the user ever signs, all third-party API keys (Alchemy, CoinGecko, The Graph) are proxied server-side and never touch the browser, and transaction state is tracked through an explicit state machine — idle → simulating → broadcasting → pending → confirmed/failed — instead of assuming a returned hash means success.

## 💼 Other work

| Project | What it is | Stack |
|---|---|---|
| **[TradeForge](https://github.com/johannesMatevosyan/tradeforge)** | Full-stack trading platform — 20 Nx libraries, 38 components, 11 REST controllers, 14 backend services | Angular · NestJS · Prisma · Nx Monorepo |
| **[TradeMind AI](https://github.com/johannesMatevosyan/trademind)** | AI-assisted trading journal that turns free-form entries into structured trade reviews instead of another passive log | Next.js · Supabase · OpenAI API |
| [angular-nest-cicd](https://github.com/johannesMatevosyan/angular-nest-cicd) | Task manager with a full CI/CD pipeline: GitHub Actions, Docker, quality gates, automatic deployment | Angular · NestJS · Nx · Docker · Vercel · Render · Supabase |

## 🛠️ Core stack

**Web3** — wagmi · viem · RainbowKit · SIWE · The Graph
**Frontend** — React · Angular · TypeScript · Next.js · Tailwind CSS
**State & data** — TanStack Query · Zustand · RxJS · NgRx
**Backend** — NestJS · Node.js · GraphQL · PostgreSQL · Prisma
**Tooling** — Nx Monorepo · Module Federation

## 🌐 Elsewhere

- Portfolio & case studies: [johannesmatevosyan.dev](https://johannesmatevosyan.dev)
- LinkedIn: https://www.linkedin.com/in/hovhannes-matevosyan/
