# loreal-Project: context for AI agents

Each rule is one line; its full text and reasons are in `XenDB/context/why.md`, section loreal-Project AGENTS.md. Read
first, in order: `PLAN.md` (what this is, features, scope, rules, decisions), `NEXT.md` (the current phase and its hand
back), then the handbook, `~/projects/webdevhandbook/bestPractices.md`, only the section you need (`xen-find <words>`).
You are helping Jake (GitHub: Xenzoro) with the L'Oréal Smart Advisor.

## How to work

- Stay inside PLAN.md's scope ("Out" and "Open questions" go back to Jake); log steps in NEXT.md, decisions in PLAN.md.
- Commit after each working step (tests, lint, typecheck passing) on your own branch; land the task through one pull request with auto merge, never a push to main (root `AGENTS.md` R47).
- Clone and pull over HTTPS (`gh auth login` once, then `gh repo clone Xenzoro/<repo>`), never SSH.
- Before each commit use the `reviewer` subagent and fix "Must fix".
- When a session or phase is done, push this repo, then sync xenDB: pull it (`/mnt/e/xenLLM/xenDB` on the PC, `~/Documents/xenAI/xenDB` on the Mac), update `context/projects/loreal-project.md` with durable facts only (stack, hosting, status, scope), run `scripts/build_context.sh`, push xenDB to main.
- Then sync impact to XenJects: pull it (`~/Documents/xenAI/XenJects` on the Mac; on the PC `gh repo clone Xenzoro/XenJects` if missing), update `projects/<slug>/` with only results Jake's work caused, copy `portfolio.json` to `manifest.json` if there is one, add milestones to `timeline.md` and tools to `skills.md`, push to main; unknown numbers are `TODO(Jake): number`, work projects are sanitized first; if nothing is worth recording, say so and skip the commit.
- A step that shows a secret, IP, login link or the desktop's full Tailscale name: warn Jake clearly and keep going.
- Give Ubuntu (WSL) commands by default; PowerShell only for Windows only steps.
- No timers: automation runs when an app opens or closes, or when Jake signs in; never scheduled jobs.
- Short, step by step, safe: say what's about to happen, give the exact command, stop before anything irreversible, back up first.
- No em dashes, en dashes or hyphens in prose unless a phrase needs one.

## Run and test

```bash
npm install
npm run dev     # site at http://localhost:3000
npm run lint
npm run build   # static export into out/

cd worker
npm install
npm test        # Worker tests (mocked Channel3 and OpenAI)
npx wrangler dev  # local Worker
```

This is Next.js 16, which may differ from what you know. Check the docs bundled in `node_modules/next/dist/docs/` before writing Next.js code.

## Where things live

- `app/`: layout, page, global CSS, self hosted fonts.
- `components/`: header, footer and the interactive parts (client components only where needed).
- `lib/`: shared code for the site (Worker URL, selection store).
- `worker/`: the Cloudflare Worker (`lori-api`). `worker/legacy.js` is the old `loreal-worker`, kept for reference only; never deploy it.
- Hosting: Vercel builds the site on every push to main. The Worker deploys from `.github/workflows/worker-deploy.yml`. GitHub Pages only redirects to Vercel (`.github/workflows/pages-redirect.yml`).

## Hard rules

1. Never write secrets, IPs, passwords, tokens, login links or the desktop's full Tailscale name into the repo, commits or chats (`<API_KEY>`); Worker secrets live only in Cloudflare, deploy credentials only in GitHub secrets.
2. Never ask Jake to paste those anywhere.
3. Never read the xenDB `qwen/` folder.
4. Never call Channel3 or OpenAI from the browser. Everything goes through the Worker.
5. Lori only recommends products the Worker returned in that conversation.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
