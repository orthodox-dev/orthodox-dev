# Hi, I'm Brian

I'm a solo builder. I make small, practical web apps for things I actually need, like voice practice, document cleanup, sales training, and study. I build them with Grok as my coding partner. I plan, it helps me write and test, and I keep iterating until the tool is useful. As I become more familiar with these tools and the best workflows I plan to look more into developing tools for my small business projects and hopefully building an entire set of tools and agents to help me run my day to day projects!

## Built with Grok

I build iteratively with Grok Build (CLI + editor) and Cursor. I plan in markdown first, then let the agent implement, test, and refine.

**How I plan**

- Every app starts with `START_HERE.md` (the brief for a new session) and an append-only `LOG.md` (the build log).
- Larger projects add `AGENTS.md` (the rules and handoff state for the agent) and `PLAN.md` (the plan before code).
- Shared notes cover the whole workspace: `PATHS.md` (where each project lives) and `DECISIONS.md` (an append-only record of decisions).

**How the work moves**

- Develop on `bot-*` branches and keep `main` stable, since the live sites deploy from `main`.
- Check changes locally, get a review pass, then merge. I decide when anything is pushed.

**Agent routing**

- A primary Grok Bot routes work to specialist bots: `coder-v1` for code, `astro-review` for the review pass before a commit, `ui-taste` for UI advice, and `ticket-router` for tickets.

## Grok Bot skills and bot team

Beyond Grok as a coding partner, I run a small team of Grok Bots, each with a set role, and keep the rules we learned as reusable skills.

- **Coding:** a general coder, a review pass before commit, a UI/UX advisor, a ticket router, and a bot designer for new bots.
- **Business desks:** a land sales desk (inbound front desk, property research, listing creatives, contracts to close) and an eBay desk (photo intake sorting, listings, image creatives, buyer messages).
- **Game pipelines:** separate art, engine, and asset pipelines for my games.
- **Specialists:** Orthodox saint coloring pages made as SVG files with Inkscape, plus an X-bookmark scout that builds demos.
- **Reusable skills:** every new app starts with an append-only `LOG.md` and a plain-language `START_HERE.md`; `AGENTS.md` records the branch, stack, and what's done and next, so a new agent can continue from the files alone.
- **Standing rules kept as skills:** new bots go through the bot designer; before any login, the bot asks whether to use my local connection or the cloud; regular health checks audit bot routines for wasted tokens and scan recent chats for friction, then propose fixes for me to approve.

## What I'm building

| Project | What it does | Status |
|---|---|---|
| **[Cantara](https://lemonchiffon-chamois-754344.hostingersite.com/)** | A browser-based vocal studio: find your range, practice patterns, and sing along to sheet music. Audio stays on your device. | In development |
| **[PointWise](https://mistyrose-heron-485971.hostingersite.com/)** | A local Melaleuca point catalog and cart built from the June 2026 price list. | In development |
| **Liturgy Learn** | An annotated reader of the Coptic Orthodox Liturgy of Saint Basil. | In development |
| **PDF Studio** | A local PDF toolkit: PDF to Word, page extraction, and tables to Excel. It runs in the browser on your own machine. | Working locally |
| **[Step by Step](https://deepskyblue-antelope-756920.hostingersite.com/)** | A flashcard and study site with Bible study cards, team games, a Jeopardy mode, language packs, and a drawing mode. | In development |
| **Freedom First** | A sales-call trainer. You practice a closing script against simulated prospects with different personalities, get judged beat by beat, and see a score at hang-up. Uses voice in and voice out. | Working locally |

## How I work

- Plan first, then build in small steps that I can check.
- Each app keeps a `START_HERE.md` and a `LOG.md`, so anyone, including me in a month, can pick it up.
- Stable code lives on `main`, and work happens on branches.

## Find me

- X: [@CraneOfTruth](https://x.com/CraneOfTruth)
- Live work: [Cantara](https://lemonchiffon-chamois-754344.hostingersite.com/)
             [PointWise](https://mistyrose-heron-485971.hostingersite.com/)
             [Step by Step](https://deepskyblue-antelope-756920.hostingersite.com/)
