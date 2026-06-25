# Website Automation Agent

> A mini "Browser Use" — a GenAI agent where an **LLM is the brain** and
> **Playwright is the hands**.

The agent perceives a web page (its interactive elements, plus a screenshot on
vision models), decides on a **single** next action, executes it through a tool,
observes the result, and repeats this **perceive → reason → act → observe** loop
until the task is done.

> [!NOTE]
> "Website" refers to the **sites the agent automates**, not a site it serves.
> This is a **terminal CLI**, not a web app — there is no frontend, web server, or
> database. You run it from a shell; it drives a real Chromium window and
> prints/saves its trace.

---

## Table of contents

- [How it works](#how-it-works)
- [The brain is provider-swappable](#the-brain-is-provider-swappable)
- [The demo task](#the-demo-task)
- [Requirements](#requirements)
- [Setup](#setup)
- [Run](#run)
- [Inspect a run](#inspect-a-run)
- [Test & typecheck](#test--typecheck)
- [Configuration (`.env`)](#configuration-env)
- [How it works (short version)](#how-it-works-short-version)
- [File structure](#file-structure)
- [Further reading](#further-reading)

---

## How it works

```
   ┌──────────────┐        ┌───────────────────┐        ┌───────────────┐
   │   PERCEIVE   │        │      REASON       │        │      ACT      │
   │  screenshot  │  ───▶  │  LLM picks ONE    │  ───▶  │  Playwright   │
   │ + element    │        │  tool call (with  │        │  runs the     │
   │   list       │        │  real coords)     │        │  tool         │
   └──────────────┘        └───────────────────┘        └───────┬───────┘
          ▲                                                      │
          │                      OBSERVE                         │
          └──────────  result fed back into memory  ◀────────────┘
```

Each turn the model gets the page's interactive elements as a numbered list with
the **real DOM coordinates** of every element, e.g. `[3] textbox "Search" @ (412,
286)`. It then clicks `clickOnScreen(412, 286)` with grounded numbers instead of
guessing pixels off the image — the **hybrid "set-of-marks"** strategy. Nothing
about the target page is hardcoded: no fixed selectors, no fixed coordinates. The
agent re-discovers the page every run.

## The brain is provider-swappable

Two brains are built in, behind one provider-neutral interface (`Brain.decide()`),
so swapping or adding a provider is a one-file change in [src/brain.ts](src/brain.ts):

- **Groq** *(shipped default)* — Llama 3.3 70B. Free, very fast, and a high rate
  limit (~30 req/min vs Gemini's ~5). Text + function calling; it drives off the
  page's element list (real DOM coordinates), so it needs **no vision**.
- **Gemini** — 2.5 Flash. **Vision** + function calling. Lower free-tier limits.

## The demo task

When you run with no task argument, the agent runs the built-in default:

1. Navigate to `https://ui.shadcn.com/docs/forms/react-hook-form`.
2. Discover the form's input fields on the page (e.g. a "Name"/"Title" field and a
   "Description" field).
3. Fill them in autonomously — the LLM decides what to type and where.

> **Nothing about the target page is hardcoded** — no fixed coordinates, no fixed
> selectors. The agent re-discovers the fields every run. (When this was built,
> the live page's fields were labelled *"Bug Title"* and *"Description"*, not
> "Name" — and the agent handles that without code changes. That is the entire
> point of the GenAI approach.)

---

## Requirements

- **Node.js 20+**
- A **Groq API key** (free, no credit card): get one at
  <https://console.groq.com/keys>. _(Or a Gemini key if you set
  `LLM_PROVIDER=gemini`.)_

## Setup

```bash
# 1. Install dependencies (also downloads the Chromium browser via postinstall)
npm install

# If the browser wasn't fetched automatically, run it explicitly:
npx playwright install chromium

# 2. Configure your environment
cp .env.example .env
#   then edit .env and set GROQ_API_KEY=...  (LLM_PROVIDER defaults to groq)
```

> [!TIP]
> The `postinstall` step downloads a ~120 MB Chromium build. If `npm install`
> reports a failed step, it is almost always this download timing out on a slow
> or interrupted connection — just re-run `npm install`, or fetch the browser
> directly with `npx playwright install chromium`. The npm packages themselves
> are unaffected.

## Run

The agent takes a **free-text task**. CLI wins over `.env`; with no task it runs
the built-in default (fill Name + Description on the shadcn form page).

```bash
# Default task — fill the shadcn form's Name + Description:
npm start

# Any task — the agent navigates to the site itself:
npm start -- "open youtube and search for lofi beats"

# Any task with an explicit starting page:
npm start -- --url https://duckduckgo.com "search for playwright automation"
```

You can also drive it from `.env` instead of the CLI: set `TASK=...` (and
`TARGET_URL=...` for the starting page) and just run `npm start`.

> **Rate limits.** Groq's free tier is generous (~30 req/min, thousands/day),
> so a full task (~5–8 requests) runs comfortably. If you switch to Gemini, its
> free tier is much tighter (~5/min, ~20/day on some keys) — enough for only a
> few full runs per day. Either way the agent automatically waits out a
> per-minute limit by honoring the server's retry hint, then retries.

You'll see the browser open (set `HEADLESS=true` in `.env` to hide it), the agent
narrate each perceive→reason→act step, and a final run report:

```
========== RUN REPORT ==========
run id      : 2026-06-23T...
task        : Find the form's Name (or Title) and Description input fields ...
status      : SUCCESS ✅
turns used  : 6
reason      : Task complete. ... Verified filled fields: [37] "Bug Title" = "Ada Lovelace"; ...
trace + shots: runs/<id>/  (trace.jsonl, step_*.png, final.png)
================================
```

## Inspect a run

Every run writes to `runs/<runId>/`:

- `step_<n>.png` — full-resolution screenshot the agent saw on turn *n*
- `final.png` — the page at the end of the run
- `trace.jsonl` — one JSON line per turn: `{ step, thought, tool, args, result,
  screenshotPath, latencyMs, promptVersion }`

Open the JSONL next to the screenshots to **replay exactly what the agent saw and
decided** — this is the substrate for debugging and failure analysis.

```bash
cat runs/<runId>/trace.jsonl | jq .
```

## Test & typecheck

```bash
npm test        # unit tests: tool dispatch + Zod schema validation (no browser, no LLM)
npm run typecheck
```

The tests exercise the tool registry without a browser or an API key, so they run
offline in milliseconds — they prove the structured-output contract (Zod
validation, unknown-tool handling, graceful error results) the loop relies on.

---

## Configuration (`.env`)

| Variable | Default | Meaning |
|---|---|---|
| `LLM_PROVIDER` | `groq` | Brain provider: `groq` or `gemini`. |
| `GROQ_API_KEY` | — | **Required when provider=groq.** Your Groq key. |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Text + function-calling model. |
| `GEMINI_API_KEY` | — | Required only when provider=gemini. |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Vision + function-calling model. |
| `TASK` | _(empty)_ | Optional free-text task; CLI arg overrides it. Empty ⇒ default form fill. |
| `TARGET_URL` | shadcn forms page | Starting page (default task) / page opened before a custom task. |
| `MAX_TURNS` | `15` | Hard cap on the agent loop. |
| `HEADLESS` | `false` | Run the browser hidden. |
| `STEP_DELAY_MS` | `13000` | Delay between steps (stays under free-tier rate limits). |
| `VIEWPORT_WIDTH` / `VIEWPORT_HEIGHT` | `1280` / `1024` | Browser viewport. |
| `LOG_LEVEL` | `INFO` | `DEBUG` for full per-step detail (incl. chain-of-thought). |

> The `groq` default above is what [.env.example](.env.example) ships with. If
> `LLM_PROVIDER` is removed from the environment entirely, the bare-code fallback
> in [src/config.ts](src/config.ts) is `gemini` — so keep the variable set to make
> the provider explicit.

Secrets live in `.env`, which is **gitignored** — never commit it. `.env.example`
documents every variable with no secrets.

## How it works (short version)

```
openBrowser → navigateToUrl(TARGET_URL)
   │
   ▼  ┌─────────────────────────────────────────────── loop (maxTurns cap) ──┐
   └─▶│ PERCEIVE   takeScreenshot + getInteractiveElements (numbered, w/coords)│
      │ REASON     brain.decide(): system + task + memory + observation → 1 call│
      │ TRACE      append step to runs/<id>/trace.jsonl + log                  │
      │ ACT        dispatch the tool (Zod-validated) → observation             │
      │ REMEMBER   append (action, result) to short-term memory                │
      └── repeat until finish() (verifies fields filled) or maxTurns ──────────┘
```

The element list gives the model the **real DOM coordinates** of each field, so it
clicks `clickOnScreen(x, y)` with grounded numbers instead of guessing pixels from
the image (the "hybrid set-of-marks" strategy). See
[ARCHITECTURE.md](ARCHITECTURE.md) for the full design and the rationale behind
every decision.

### Built-in guardrails

The loop ([src/loop.ts](src/loop.ts)) is hardened against the usual agent failure
modes:

- **Hard turn cap** (`MAX_TURNS`) — the agent can never run forever.
- **No-tool-call nudge** — if the model replies without calling a tool, the loop
  feeds that back so it self-corrects.
- **Stuck-loop abort** — the same tool + args repeated twice in a row aborts the run.
- **Anti-hallucination finish gate** — for the default form task, a `finish` is
  vetoed until the required fields are actually filled (re-checked against the DOM).
- **Self-correcting tool errors** — bad args (Zod), unknown tools, off-screen
  clicks, and typing with nothing focused all return an error *result* the model
  can recover from, never a crash.
- **Rate-limit backoff** — transient 429/5xx/network errors retry with backoff that
  honors the server's own retry hint.

## File structure

```
Website_Automation_Agent/
├── .env.example              Documented template for .env (copy → .env, add keys)
├── .gitignore                Ignores .env, node_modules/, dist/, runs/, …
├── package.json              Scripts (start/test/typecheck) + dependencies
├── package-lock.json         Locked dependency tree
├── tsconfig.json             TypeScript config (strict, ESM, noEmit)
│
├── README.md                 You are here — how to set up, run, and inspect
├── ARCHITECTURE.md           Full design & the rationale behind every decision
├── NOTES.md                  Deep-dive study companion (viva walkthrough)
├── PLAN .md                  Original build brief / implementation spec
│
├── src/
│   ├── run.ts                CLI entry: parse args, run the agent, print + save report
│   ├── loop.ts               perceive→reason→act→observe loop + all failure guards
│   ├── brain.ts              Provider-neutral LLM client: Gemini + Groq + retry/backoff
│   ├── prompts.ts            System/persona prompt, tool contract, few-shot, version
│   ├── memory.ts             Short-term history + token-economy trimming
│   ├── config.ts             Env-driven config (validated)
│   │
│   ├── tools/                The agent's "hands" — every action the LLM can take
│   │   ├── session.ts        Live browser state (browser/context/page) shared by tools
│   │   ├── browser.ts        openBrowser, navigateToUrl, scroll, closeBrowser
│   │   ├── interaction.ts    clickOnScreen, doubleClick, sendKeys (with focus guards)
│   │   ├── perception.ts     takeScreenshot, getInteractiveElements (set-of-marks)
│   │   └── registry.ts       Zod schemas + tool declarations + dispatch + finish
│   │
│   └── observability/        The agent's "memory on disk"
│       ├── logger.ts         Structured logger (runId / stepId, level-gated)
│       └── trace.ts          Append step records to runs/<id>/trace.jsonl
│
├── tests/
│   └── tools.test.ts         Unit tests for dispatch + schema validation (no browser/LLM)
│
└── runs/                     Per-run screenshots + trace.jsonl (created at runtime, gitignored)
```

## Further reading

- **[ARCHITECTURE.md](ARCHITECTURE.md)** — what the agent is, how it works, and the
  reasoning behind every design choice.
- **[NOTES.md](NOTES.md)** — a top-to-bottom study companion that walks the whole
  project end to end.
- **[PLAN .md](PLAN%20.md)** — the original build brief the implementation followed.
