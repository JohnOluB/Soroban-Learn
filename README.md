# soroban-learn

> An interactive, browser-based learning platform for Soroban smart contract development
> on Stellar — write Rust contracts, compile them, deploy to Futurenet, and learn by doing.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Drips Wave Program](https://img.shields.io/badge/Drips-Wave%20Program-8B5CF6)](https://drips.network)

---

## Overview

`soroban-learn` removes the single biggest barrier to Soroban adoption: the local
toolchain setup. New developers no longer need to install Rust, the Soroban CLI,
Docker, or configure a local Stellar node just to write their first contract.

Instead, they open a browser, pick a lesson track, and start writing real Rust/Soroban
code in an embedded Monaco editor — with instant compilation feedback, test results,
and live deployment to Stellar Futurenet. Lessons are MDX-based and fully
community-contributable, making it easy to keep content current as Soroban evolves.

---

## Technical Architecture

- **Framework:** Next.js 14 App Router with TypeScript — split-pane lesson pages
  use React Server Components for MDX content rendering and client components for
  the live editor and execution panel
- **Code Editor:** Monaco Editor (`@monaco-editor/react`) configured with Rust
  language support, Soroban SDK type hints, and custom themes — same engine that
  powers VS Code
- **Compilation Service:** Dockerized Rust compilation API (`soroban contract build`
  under the hood) exposed via a Next.js API route — accepts raw Rust source, returns
  WASM binary or compiler errors with line numbers mapped back to the editor
- **Execution & Testing:** Compiled contracts are deployed to Stellar Futurenet via
  the Soroban RPC, with test invocations run against real ledger state and results
  streamed back to the browser
- **Content System:** MDX lessons in `content/tracks/` with frontmatter metadata
  (track, difficulty, prerequisites, contractTemplate) — parsed at build time via
  `next-mdx-remote` and rendered alongside the editor in a resizable split pane
- **Progress Tracking:** User lesson progress stored in PostgreSQL via Prisma,
  keyed to wallet address — no email/password required, sign in with Freighter

---

## 💧 Drips Wave Program

This repository is an active participant in the
**[Drips Wave Program](https://drips.network)** — a funding mechanism that rewards
open-source contributors for resolving scoped GitHub issues with on-chain streaming
payments.

### How to Contribute & Earn

**Step 1 — Register on Drips**
Visit [drips.network](https://drips.network) and connect your Ethereum-compatible wallet
(MetaMask, Rainbow, etc.). Your wallet address is where reward streams will be sent.

**Step 2 — Browse Open Issues**
Head to the [Issues tab](../../issues). Issues are labeled by complexity tier:

| Label           | Complexity | Typical Scope                                                                   |
|-----------------|------------|---------------------------------------------------------------------------------|
| `drips:trivial` | Trivial    | Fix a typo in a lesson, add a code hint, improve an error message in the editor |
| `drips:medium`  | Medium     | Write a new MDX lesson, add an editor feature, improve compiler error mapping   |
| `drips:high`    | High       | New lesson track, WASM execution sandbox, progress dashboard, mobile layout     |

**Step 3 — Claim an Issue**
Comment `/claim` on the issue you want to work on. The maintainer will assign it.
Only one contributor may hold a claim at a time.

**Step 4 — Submit Your Work**
Open a Pull Request referencing `Closes #XX`. New lessons must follow the MDX
frontmatter schema and include a working contract template. Editor and UI changes
must be tested across light and dark mode.

**Step 5 — Get Paid**
Once your PR is merged, your wallet is registered in the Drips stream for the bounty
tied to that issue's complexity tier. Payments stream continuously — no invoices needed.

> Questions? Open a Discussion or drop a comment in the issue thread.

---

## Project Structure
```
soroban-learn/
├── src/
│   ├── app/
│   │   ├── lessons/              # Lesson route: split pane (MDX + Monaco editor)
│   │   ├── playground/           # Free-form sandbox editor with no lesson content
│   │   ├── dashboard/            # Learner progress, completed lessons, XP tracker
│   │   └── api/                  # compile/, deploy/, test/ route handlers
│   ├── components/
│   │   ├── editor/               # MonacoEditor wrapper, toolbar, output console
│   │   ├── lessons/              # LessonSidebar, LessonContent, ProgressBar, HintPanel
│   │   ├── ui/                   # Button, Badge, Modal, Tabs, Tooltip (shared primitives)
│   │   └── layout/               # Navbar, SplitPane, ThemeToggle, WalletButton
│   ├── hooks/                    # useCompiler, useDeployment, useLessonProgress
│   ├── lib/                      # Prisma client, Soroban RPC client, MDX parser
│   ├── utils/                    # Error mappers, WASM helpers, address formatters
│   └── styles/                   # Tailwind config, Monaco theme overrides
├── content/
│   ├── tracks/
│   │   ├── beginner/             # Hello World, Token Basics, Storage Patterns
│   │   ├── intermediate/         # Auth, Events, Cross-Contract Calls
│   │   └── advanced/             # Custom Tokens, Escrow, DEX Integration
│   └── lessons/                  # Shared lesson MDX components and partials
├── contracts/
│   ├── examples/                 # Fully worked example contracts per lesson
│   └── templates/                # Starter templates loaded into editor per lesson
├── tests/
│   ├── unit/                     # Compiler service, MDX parser, progress hooks
│   └── integration/              # Full lesson flow, editor compilation, deploy tests
├── public/                       # OG images, favicon, lesson track cover art
├── config/                       # Zod env schemas
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

---

## Lesson Track Overview

### 🟢 Beginner
- **Lesson 1** — Hello Soroban: Your first contract, build and deploy
- **Lesson 2** — Storage 101: Persistent, instance, and temporary storage
- **Lesson 3** — Token Basics: Implement a simple SEP-41 token

### 🟡 Intermediate
- **Lesson 4** — Authorization: `require_auth()` and multi-party signing
- **Lesson 5** — Events: Emitting and indexing contract events
- **Lesson 6** — Cross-Contract Calls: Invoke other deployed contracts

### 🔴 Advanced
- **Lesson 7** — Custom Tokens: Full SEP-41 implementation with allowances
- **Lesson 8** — Escrow Contracts: Trustless fund holding with dispute resolution
- **Lesson 9** — DEX Integration: Path payments and liquidity interaction

---

## Quick Start
```bash
cp .env.example .env
# Fill in: SOROBAN_RPC_URL, DATABASE_URL, FUTURENET_PASSPHRASE

npm install
npm run dev
```

Open [http://localhost:3000/lessons](http://localhost:3000/lessons) to browse the
lesson tracks.

### Writing a New Lesson (Contributors)
```mdx
---
title: "Your First Token"
track: "beginner"
difficulty: "easy"
prerequisites: ["hello-soroban"]
contractTemplate: "templates/token-starter.rs"
---

## What You'll Learn

In this lesson you'll implement a minimal SEP-41 token contract...

<Hint>
  Remember to call `require_auth(&env, &from)` before any transfer.
</Hint>
```

---

## License

MIT © soroban-learn contributors
