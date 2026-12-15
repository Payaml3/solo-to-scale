<!-- Source of the handbook. The Claude Docs view is generated from this file by publish-views. Edit here. -->
# Startup Operating System: Zero to Scale


## What the system is

One version-controlled system runs the startup from first idea to scale. Claude reasons, the repository remembers, and the founder decides.

| Component | Role | Holds |
| --- | --- | --- |
| Claude Project | Management and reasoning: strategy, discovery, product, architecture decisions, reviews | Instructions plus 8 knowledge files, nothing else |
| GitHub repository | Source of truth | Approved docs, specs, decisions, status, code, tests, history |
| Claude Code | Technical execution: build, test, refactor, maintain docs | Short sessions, one story group each |
| Artifacts | Live views for reading and sharing | Generated from the repo, never edited as the source |

**Five rules hold everything together:**

1. **The repo is the memory.** If a decision isn't in the repo, it doesn't exist. Chats can be thrown away once their decisions are saved.
2. **Nothing becomes Approved without the founder's words.** Everything else stays Proposed, Assumption or Open.
3. **Merging a pull request is approval.** An open PR means Proposed; once merged, it's Approved.
4. **One copy of each thing.** The protocol, the tokens and each requirement live in one file; everything else points to it. This handbook is a view too: its source is docs/handbook.md in the solo-to-scale plugin repo.
5. **Prototype is not production.** Every stage has a gate, and going live has its own gates.

## Day 0 setup

Setup takes about an hour and one Claude Code session, once per startup.

- [ ] **Account plugins:** founder, Superpowers, marketing, and brand-skills (added as a marketplace from `cofoundy/brand-skills`)
- [ ] **GitHub repository** created, private, default branch `main`
- [ ] **Install the solo-to-scale plugin and run its `init` skill** in a Claude Code session named `<Project> · OPS Operating system`, using a mid-tier model
- [ ] **Install repo skills** during init:
  - Spec Kit (`.claude/skills/speckit-*`)
  - brand-skills (`npx skills add cofoundy/brand-skills`)
  - design skills from [docs/design.md](design.md): `ui-ux-pro-max` (plugin marketplace) and Emil Kowalski's skills (`npx skills@latest add emilkowalski/skills`); `app-store-screenshots` only for a mobile app
  - Superpowers and founder enabled in `.claude/settings.json`
- [ ] **Review and merge the init PR.** That merge approves the protocol.
- [ ] **Create the Claude Project:**
  - paste `founder/claude-project/instructions.md`
  - add the 8 knowledge files listed in `knowledge.md` from GitHub
- [ ] **Create the Monday scheduled task** from `founder/claude-project/weekly-review-task.md`: weekly review, then refresh the views
- [ ] **Check the hooks** in the first Claude Code session: the HANDOFF summary appears and the status line shows context %
- [ ] **Add secrets** to GitHub (API keys, denylists) as `status.md` lists them. Never commit them.
- [ ] **Run the `doctor` skill** until nothing is broken. It lists what's left to do and fixes what it can.

**Quick start.** In a hurry, `init` asks only for the name and the company goal, and takes defaults for the rest (every role's heartbeat off, no budgets, cross-review off, no hosting). It writes the goal into `founder/goals.json`, then offers three starter tickets (first customers, the first slice, the setup steps) and opens them only if you say yes. You set objectives and change any default later, in a pull request.

**The doctor (`tools/doctor.py`).** One command checks the setup in the repo and on GitHub and says, for each item, whether it's **broken**, **to do**, **unknown** (it couldn't check), **info** or **ok**, with the fix and where the handbook explains it:

- **In the repo:** `founder/project.json`, the workflows, the founder files each behind its gate (team, heartbeats, dashboard, portfolio, goals), the company goal and objectives, and a budget for every role whose heartbeat is on.
- **Hosting:** whether the Cloudflare secrets and `PORTFOLIO_TOKEN` are set when the dashboard or the portfolio needs them. It checks only that they are set, never their values: the workflow passes it true or false.
- **On GitHub:** the labels the team uses, a run in the last 72 hours from each role whose heartbeat is on, and whether the last dashboard build passed.

`python tools/doctor.py --offline` checks the repo only, and `--json` prints the list for tools. `--repair` fixes what's safe on a branch: it writes an empty `goals.json`, adds the founder files to their gates and creates missing labels; the `doctor` skill opens the PR for you to merge. The goal itself, budgets and secrets stay yours. The same list is the **Setup** card at the top of the dashboard's Overview, and each session starts with a one-line reminder while anything is left.

## Repository map

Each kind of information has exactly one home. If something seems to belong in two places, one of them becomes a link.

| Path | Holds | Updated by |
| --- | --- | --- |
| `CLAUDE.md` | Imports AGENTS.md, the instructions shared by Claude and Codex: standing rules, invariants, stack, commands, model choice. The two together stay under 200 lines | Founder approval only |
| `HANDOFF.md` | Build state, next story groups, known gaps, where to start | `handoff` skill |
| `founder/operating-protocol.md` | The protocol: the only copy | Founder approval only |
| `founder/status.md` | Objectives in words, stage, risks, founder items, weekly focus | `handoff`, `weekly-review` |
| `founder/goals.json` | The goal tree as data: North Star, cycles, objectives, key results and initiatives (the `decision` gate) | Founder; `okr-plan` drafts it, agents propose values in a PR with `tools/goals.py update` |
| `founder/finance.json` | Cash, monthly revenue, fixed costs and one-off items, for runway on the dashboard (the `spend` gate) | Founder |
| `founder/decisions.md` | Business register (`B-`): GTM, pricing, brand, legal, hiring | `record-decision` |
| `founder/business-context.md` | Problem, customer, evidence, model, positioning, regulation | Discovery chats |
| `founder/brand.md` | Name, positioning line, voice, wording rules | brand-skills |
| `founder/playbook.md` | This journey's stage-gate table: each stage's gate, the evidence it was met, and its status (To do, Current, Passed or Deferred) | `weekly-review` |
| `founder/artifacts.md` | Registry of live views: ID, type, sources, last published commit | `publish-views` |
| `founder/dashboard.json` | Where the startup dashboard is served (`pm.<domain>`) and which documents it shows | Founder (the `deploy` gate) |
| `founder/portfolio.json` | The other ventures on the portfolio overview, and where it is served | Founder (the `deploy` gate) |
| `founder/sources/` | Original source documents | Founder |
| `founder/claude-project/` | Project instructions, knowledge list, scheduled-task prompts | Bootstrap |
| `specs/<NNN-feature>/` | Spec Kit: `spec.md`, requirements, plan, data model, contracts, tasks, product register (`D-`), `ux/<screen>.md` | Spec Kit, `product-design` |
| `design/tokens.json` | Design tokens: the only source; CSS and theme files generated from it | `design-system` |
| `docs/design-system/` | Principles, token roles, component index, patterns | `design-system` |
| `docs/` | Public product docs | Build sessions |
| `apps/`, `tests/` | Code and tests | Build sessions |
| `.claude/` | Skills, hooks, `governance.json`, `settings.json` | Founder-approved PRs |
| `tools/` | Generators and checks: governance, roadmap `--json`, tokens | Build sessions |

Two more homes: founder/team.md holds the roles, epic ownership and advisor routing (heartbeats and role budgets are in founder/heartbeats.json), and every generator reads its mapping from there; founder/board/ holds the advisors' memos. Plugins that save into `founder/` (founder, brand-skills) must never overwrite `status.md`, `decisions.md` or `business-context.md`. Changes to those go through the skills.

## The journey: zero to scale

The journey runs through 7 phases and 30 stages, each ending in a gate. Inside the build stages (13 to 17), work ships in slices: shippable increments, each with an exit check. A slice is built in story groups, one per session. So: phase (A to G), then stage (1 to 30), then slice, then story group. A stage starts only when the previous gate is passed or explicitly deferred. Learning from later stages flows back to earlier ones through `record-decision`.

**Where:** P = a Claude Project chat with that prefix; Code = a Claude Code session; Task = a scheduled task.

```mermaid
flowchart LR
  A["A. Discover · stages 1-2"] -->|"gate: pain confirmed"| B["B. Define · stages 3-7"]
  B -->|"gate: MVP scope approved"| C["C. Specify and design · stages 8-12"]
  C -->|"gate: no contradictions"| D["D. Build and prove · stages 13-17, in slices"]
  D -->|"gate: release check says go"| E["E. Launch · stages 18-22"]
  E -->|"gate: go-live decision"| F["F. Grow to product-market fit · stages 23-25"]
  F -->|"gate: retention and conversion targets"| G["G. Scale · stages 26-30"]
  G -->|"gate: governance cadence running"| H(("Scale"))
```

Each phase's gate must pass before the next phase starts. The stage table below gives the detail for every stage.

| # | Stage | Where | Main skills | Output | Gate |
| --- | --- | --- | --- | --- | --- |
| **A** | **Discover** |  |  |  |  |
| 1 | Problem validation | P 01 | founder: validate-idea, competitor-matrix | `business-context.md`: problem, evidence | Pain confirmed by evidence, not assumption |
| 2 | Customer discovery | P 01 | founder: user-interviews, persona-gen | Interview notes and findings, personas | 5 to 8 interviews show pain and willingness to pay |
| **B** | **Define** |  |  |  |  |
| 3 | Business model and positioning | P 01 | founder: pricing-strategy; marketing: competitive-brief; then okr-plan | `B-` decisions; the goal tree in `goals.json` | Founder approves |
| 4 | Brand strategy | P 06 | brand-skills: naming, brand-architecture | `brand.md`, `B-` decisions | Name, trademark and domain checked |
| 5 | Product and operating model | P 02 | founder: product-brief; okr-plan refines | Product definition, operating model; OKRs and initiatives refined | Founder approves |
| 6 | UX prototype and test | P 02, Code | product-design, Claude Design; references from Mobbin or Refero | Key journeys, clickable prototype | Tested with 3 to 5 target users |
| 7 | MVP scope and launch criteria | P 02 | founder: mvp-scope | Must / Should / Won't, launch criteria | Founder approves scope |
| **C** | **Specify and design** |  |  |  |  |
| 8 | Specify | Code | Spec Kit: specify, clarify, checklist | `spec.md`, requirements, stories, journeys; open items | Every open item answered or deferred |
| 9 | Product design | Code | product-design; references from awesome-design-md, Mobbin, Refero, Land-book, Httpster, Component Gallery | `docs/design/brief.md` (references, chosen look, flows), `specs/*/ux/<screen>.md` with states and acceptance criteria | Founder approves the brief; criteria linked to stories |
| 10 | Plan the system | Code, P 03 | Spec Kit: plan, constitution; Superpowers: brainstorming | Stack, architecture, data model, contracts, security, invariants, CI/CD and environments | Founder approves architecture, threat model and Well-Architected review |
| 11 | Design system | Code | design-system, brand-skills: brand-identity | `DESIGN.md`, `tokens.json`, components, `docs/design-system/` | Founder approves foundations |
| 12 | Tasks and story groups | Code | Spec Kit: tasks, analyze | `tasks.md`, slices, story groups | `analyze` finds no contradictions |
| **D** | **Build and prove** |  |  |  |  |
| 13 | Build, one session per story group | Code 04 | Superpowers: writing-plans, test-driven-development, systematic-debugging, requesting-code-review | Code, tests, evidence | Definition of done met |
| 14 | Test at 5 levels | CI, founder | verification-before-completion | CI results, eval report | All levels pass |
| 15 | Integrate continuously | GitHub | finishing-a-development-branch | PR into `main` | Founder merges |
| 16 | Deploy continuously, to non-production | CI | (pipeline) | Every merge deployed to preview and staging | Test data only; dependencies pinned, builds signed |
| 17 | Release check | P 05, Code | release-check | Go / no-go | Go |
| **E** | **Launch** |  |  |  |  |
| 18 | Demo and website | Code, P 06 | founder: landing-page; marketing: brand-review; Magic UI or Aceternity UI sections where the site uses React | Demo instance, public site | Honesty checklist signed |
| 19 | Sandbox or beta | Code | (build) | Self-serve access with test data | External user completes the core flow |
| 20 | Design partners | P 06 | founder: go-to-market | Shadow runs or pilots on partner data | Partner confirms value |
| 21 | Production readiness | P 05, Code | release-check, security review | Security test, legal terms, service targets and error budget, alerts, restore and load tests, AI spending caps, runbooks, incident process | All readiness items closed |
| 22 | General availability | P 00 | founder: pitch-deck (announce) | Live product, pricing on | Founder go-live decision |
| **F** | **Grow to product-market fit** |  |  |  |  |
| 23 | Measure | P 00, Task | founder: metrics-dashboard | Metrics dashboard view | 5 stage metrics tracked weekly |
| 24 | Iterate | P 01, P 06 | founder: pricing-strategy, email-sequence; marketing: campaign-plan | `B-` and `D-` changes | Retention and conversion hit targets |
| 25 | Fundraise | P 00 | founder: fundraise-prep, pitch-deck | Deck, data room from repo views | Round closed or deferred |
| **G** | **Scale** |  |  |  |  |
| 26 | Team and ownership | P 00 | (process) | `CODEOWNERS`, reviewers, onboarding from repo | Every area has a human owner |
| 27 | Operations | Code, P 05 | systematic-debugging | Error-budget reviews, on-call, blameless postmortems, unit-cost tracking | Targets met for a quarter |
| 28 | Compliance and certifications | P 03, P 05 | (advisors) | Controls mapped to repo evidence | Audit passed |
| 29 | Platform and new products | Code, P 03 | Spec Kit: new `specs/NNN-*` | Architecture review, new feature specs | Architecture approved |
| 30 | Governance cadence | P 00, Task | weekly-review | Monthly and quarterly reviews, board pack | Cadence running |

## Operating rhythm

Four loops keep the system current. Only the session loop needs you every day.

| Loop | When | What happens | Your part |
| --- | --- | --- | --- |
| Session | Each story group or task | Start from `HANDOFF.md` → plan → tests first → build → checks → handoff → PR | Answer questions, merge the PR |
| Weekly | Monday, scheduled task | Weekly review with the five DORA metrics (stops early if nothing changed) → status PR → refresh views | Merge the status PR, act on blockers |
| Monthly | First Monday | Metrics, evidence, error budget and unit-cost review, stale Proposed or Open items, roadmap check, cost of Claude usage | Decide or close stale items |
| Each cycle | Cycle end (6 weeks before product-market fit, then quarterly) | `okr-plan` scores the cycle and drafts the next one in `goals.json` | Approve the next cycle's OKRs |
| Quarterly | Start of quarter | strategy check against evidence, Well-Architected review, investor or board update from views | Set objectives, approve strategy changes |

## Session rules

A session is sized by the work, closed by a handoff, and guarded by token limits.

**Naming and sections**

- Project chats start with a prefix: `00 | Founder HQ`, `01 | Business`, `02 | Product`, `03 | Architecture`, `05 | QA`, `06 | GTM`. UX goes under 02, brand under 06.
- Engineering (`04`) runs in Claude Code sessions named `<Project> · <slice or group> <name>`.
- One task per chat. Rename it with "(done)" when it's closed.

**Size: one story group per session.** A story group is 3 to 6 related stories that share files. A slice can take several sessions. Finish well before the warn limit.

**Model choice.** A session can't switch its own model, so every "Next session" line recommends one.

| Work | Model |
| --- | --- |
| Architecture, security, money, data integrity, system foundations | Strongest available |
| Routine features, docs, copy, screens, reviews, handoffs, the weekly review | Mid-tier |
| Formatting, renames, simple lookups | Smallest that works |

**Context guard (Claude Code).** Limits live in `.claude/governance.json`, and each fires at whichever comes first.

| Level | Fires at | Effect |
| --- | --- | --- |
| Warn | 60% or 100k tokens | Finish the current step, start nothing large, keep answers short |
| Handoff | 75% or 140k tokens | Stop new work and run a full handoff, then open a new session |
| After compact | Automatic summary | Re-read `HANDOFF.md` and the current task |

Project chats have no hooks. Claude offers a close when the deliverable is done, after a large document is loaded, or after about 20 exchanges.

**Two kinds of handoff**

| Kind | When | What |
| --- | --- | --- |
| Short close | Small task, or a story group within a slice | 3 lines: Done / Pending / Next; commit and push |
| Full handoff | Slice done, or the guard fires mid-slice. This is the protocol's closing summary for significant work | Summary of at most 15 lines; line-level updates to `HANDOFF.md`, `status.md` and registers; governance check; PR |

Both end with: `Next session: <name> | Model: <…> | First message: Claim issue #<n>, start from its goal chain, read AGENTS.md and HANDOFF.md, then <action>.`

## Decisions and traceability

Every decision has one row, one status and a trace to everything it touches.

| Status | Meaning | Who sets it |
| --- | --- | --- |
| Approved | Explicitly accepted (called "Confirmed" in Spec Kit registers) | Founder, in words |
| Proposed | A recommendation awaiting approval | Claude or anyone |
| Assumption | An unverified working premise | Claude or anyone |
| Open | An unresolved question | Claude or anyone |

**Two registers:**

- `founder/decisions.md` (`B-`): business, GTM, pricing, brand, legal, hiring
- `specs/<feature>/decisions.md` (`D-`, plus `C-` contradictions, `G-` gaps, `A-` assumptions): product behaviour, architecture, design, engineering

**The chain every decision is traced through:** Business objectives → product capabilities → MVP requirements → architecture → tasks → tests → release.

**Goals: North Star, OKRs and initiatives (`founder/goals.json`).** The top of the chain, as data the dashboard can count. Four layers, each linked to the one above, so every piece of agent work traces back to one number:

```mermaid
flowchart LR
  NS["North Star · goal + north_star"] --> O["Objectives O1 · 2 or 3 per cycle"]
  O --> KR["Key results O1.1 · 2 to 4 each"]
  KR --> I["Initiatives I1 · key actions, epics"]
  I --> T["Tickets · initiative:I1, goal:O1"]
```

- **When.** Once the business model (stage 3) is approved, the `okr-plan` skill (run by the chief of staff) drafts the whole tree from the business model, the investment case or plan if there is one, and the playbook. You approve it by merging its PR; it's refined when the product and operating model (stage 5) is approved. `goals.py show` prints `due: draft` until then, and the dashboard shows it.
- **North Star:** `goal`, one measurable sentence ("£10k MRR from independent studios by November 2027"), and `north_star`: its metric, unit, baseline, target, current value and `by` date.
- **Cycles:** `cycles` (`C1`, `C2`, ... with start and end). Before product-market fit a cycle is **6 weeks**, because quarterly targets are mostly guesses that early; after it, a quarter. `python tools/goals.py cycle` adds the next one after the last (`--weeks` to change it). At a cycle's end `goals.py show` prints `due: review`, and `okr-plan` scores it and drafts the next.
- **Objectives** (`O1`, ...): 2 or 3 per cycle, each with a title, `cycle` (or a `quarter` such as `2027-Q1`), an owner role, a status (`planned`, `active`, `achieved`, `cancelled`) and 2 to 4 **key results** (`O1.1`, ...): a metric, an optional unit, a baseline, a target and the current value. Outcomes, not tasks.
- **Key results prove stage gates before launch.** A key result can carry `"stage": 2`, the playbook stage whose gate it proves; the Goals tab shows that stage's status beside it. Passing the stage still goes through `weekly-review` and you.
- **Initiatives** (`I1`, ...): the key actions and epics that move one key result: a title, `key_result`, an owner, a status (`planned`, `active`, `done`, `dropped`) and an optional `epic`.
- **Progress** is how far the current value has moved from the baseline (0 when unset) to the target, from 0 to 100%; a target below the baseline (cut churn from 8% to 3%) counts down. An objective's progress is the mean of its measured key results. It's **on track** when it's no more than 10 points behind the share of its cycle (or quarter) that has passed. A 70% cycle is a good one.
- **Work names what it serves.** Tickets carry `initiative:I1` and `goal:O1`: `tools/tickets.py new --initiative I1` (it implies the objective), and a sub-ticket inherits both. While any objective is active, a ticket that names none is refused; once the active objectives have initiatives, a ticket must name one. Epics and slices in `slices.json` take `"objective": "O1"`.
- **Values change through a PR.** The owner role runs `python tools/goals.py update O1.1 --value 7` (or `update north-star`), which keeps a dated history, and you merge. The file is behind the `decision` gate, so only you set the North Star, the objectives, the targets and the initiatives.
- **Checked in CI.** `python tools/goals.py check` (also part of `check_governance.py`) fails on a malformed file, a cycle that ends before it starts, a key result naming a stage the playbook doesn't have, an initiative naming an unknown key result, or a slice naming an unknown objective. `python tools/goals.py show` prints the tree, with `advice:` lines when a cycle has more than 3 objectives, a key result count outside 2 to 4, or an objective with no initiatives.

**Approval gates (`gate`):** `founder/gates.json` lists the critical actions only the founder approves:
- hiring or changing a role, raising a budget, deploying, sending or publishing anything outside the repo
- spending money, marking a decision Approved, pricing, and anything legal
- starting a plan: with the `plan` gate on, a parent ticket's sub-tickets can't be claimed until you approve the plan (`tickets.py plan <parent>`), and a sub-ticket added later needs the new plan approved

Each gate is `ask`, `allow` or `off`. Before a gated action, an agent checks for an approval and, if there isn't one, opens an approval request as a GitHub issue, then stops that action. You answer on the issue, from anywhere, including the GitHub phone app:
- `/approve` for this action only
- `/approve always` for a standing rule, until `/revoke`
- `/revise <what to change>`: not like this. The role changes it and resubmits on the same issue (`approval.py resubmit`), and it comes back to you
- `/reject <reason>`

An approval waiting 3 days is marked overdue on the dashboard. After 14 days with no answer it expires (`approval.py expire`, run by the weekly review): it is closed as not approved and the role re-plans.

**Pause and resume any agent, from your phone.** One issue labelled `agent-controls` (`python tools/control.py issue` creates it) takes `/pause <role> [reason]`, `/pause all`, `/resume <role>` and `/resume all`. A paused role's heartbeat stops at its next start, until you resume it. Pausing is never gated; resuming a role whose budget is spent still needs the budget approval. The dashboard's agent cards have **Pause** and **Resume** buttons that open that issue and copy the command for you.

**Wake an agent now.** `/wake <role>` (or `/wake all`) on the same issue starts a check straight away instead of at the next 30-minute poll, outside the working day too, and runs that role even when the autopilot would make it wait (its last run found nothing, or its ticket stalled recently). It never lifts a pause, turns a heartbeat on, adds budget or passes the daily run cap, and the run it starts spends it; a wake nothing acted on is dropped after two hours. Each agent's page has a **Wake now** button that opens the issue and copies the command, so the dashboard holds no GitHub token and only your own comment counts. The agent shows "starting: you woke it" until the run ends.

**The daily stand-up: a voice meeting with your AI team and the board.** A spoken meeting on your own PC, with open-source models only: no GitHub Actions and no paid API. Whisper (whisper.cpp) turns what you say into text, a local model in Ollama (gemma3:4b, or gemma3:12b with an NVIDIA GPU) thinks for each member, and Piper speaks, each member with its own voice and its own portrait.

- **Set up once.** From the repo folder on Windows: `powershell -ExecutionPolicy Bypass -File tools\meeting\setup-windows.ps1` (Linux or macOS: `bash tools/meeting/setup.sh`). It installs Ollama, whisper.cpp and Piper with Persian and English voices into `~/.s2s-meeting` (about 4 to 10 GB) and writes `~/.s2s-meeting/config.json`. Options: `-Model`, `-Whisper small` (faster, less accurate), `-Language en`, `-At 10:30`, `-NoSchedule`, `-Remove`.
- **It waits for you.** Every working morning at 09:00 the room opens in your browser (`http://localhost:8765`, also the dashboard's **Meeting room** tab) and nothing runs until you press **Start**. Start is your approval for that meeting.
- **Just talk.** When you pause, the team hears you and the member you named answers first; speak at any time to interrupt whoever is talking. Otherwise the chair runs the agenda: an opening, each member with open work, each blocker, one point from each board advisor, what waits on you, the close. Headphones stop the room hearing itself.
- **At most 30 minutes.** `standup.minutes` in `founder/heartbeats.json` (5 to 60); in the last 5 minutes the chair closes, and at the limit the meeting ends whatever happens. `standup.language` is `fa` or `en`.
- **Blockers become tickets you approve.** Each blocker is settled in the room as a proposed ticket, unblock or decision. Nothing is created during the meeting: afterwards you edit the minutes, tick the tickets you want, and **Save** creates them with `tools/tickets.py` and puts the minutes on GitHub as one closed issue labelled `standup`, with your own `gh` sign-in. The dashboard shows the last minutes.
- **Your own pictures.** Every seat has a drawn portrait; put a picture in `founder/avatars/<seat>.png` (or .jpg, .webp, .svg; for example `engineer.png`, `risk-advisor.jpg`, `founder.png`) to use it instead.
- **Speed.** Each answer takes about 1 to 3 seconds with an NVIDIA GPU, and up to 10 or more on a CPU only; the room prepares the next speaker while the current one talks. The room listens on 127.0.0.1 only and refuses requests from any other site. Ticket titles and your words reach the model only as marked data, and nothing said in the room approves anything.

Only your own GitHub account's words count. A pull request that changes a gated file needs you to add the `founder-approved` label; the `founder-gates` check blocks it until you do. Anything unclear fails closed.

**Recording a decision (`record-decision`):**

1. Add a row with the next ID, the status, the date and the founder's exact words.
2. Search the traceability files for every affected doc, story, test and slice.
3. Prepare the edits, and apply them only when the founder says so.
4. Run the governance check and commit with the ID in the message.

**What the governance check enforces in CI:**

- every cited ID exists in a register
- statuses are valid
- a finished slice comes with a `HANDOFF.md` update
- the protocol exists in one file only
- raw colours and spacing appear only in the token files
- `status.md` is no more than 14 days old (a warning); AGENTS.md plus CLAUDE.md stay under 200 lines; pull requests over 400 changed lines get a warning; generated files (role definitions, skill copies, view data) match their sources

## Quality

Nothing ships on a claim. Every acceptance criterion has a passing test or a written manual check, and five levels sit between code and a release.

**Definition of done, for every story:**

- Tests were written from the acceptance criteria first, including concurrency and fault tests where risk is high.
- Lint, type checks, tests and the release gate pass. No test was weakened to make it pass.
- State changes are audited. No secrets or real personal data are in the change.
- Screens follow their spec and the design system, and pass the accessibility checks.
- User-facing text is honest: prototypes are labelled, with no invented clients, certifications or figures.
- Evidence is recorded in the test map.

**Five test levels:**

| Level | What | When |
| --- | --- | --- |
| 1. Story tests | Unit and property tests from the acceptance criteria | Every commit |
| 2. Integration | Modules, database and API together; concurrency and fault cases | Every PR |
| 3. Release gate | Independent evaluation suites: attacks, faults, accuracy, performance limits | Every PR, and nightly |
| 4. CI checks | Lint, types, secrets scan, generated docs current, governance, site and accessibility checks | Every push |
| 5. Human check | Slice exit check or demo, screenshots against specs, founder review | Every slice |

**Release check (`release-check` skill):** runs every level, reads the latest evaluation report, and lists open gaps and missing founder items. It returns go or no-go in 15 lines or fewer, before every demo and every launch.

**Production readiness is its own set of slices, not a final review.** Before real customers or real data:

- security review and penetration test
- legal terms, privacy and data-processing terms, including the AI provider's data terms
- monitoring, alerting, runbooks and an incident process
- backups and recovery tested
- load test at expected volume
- any regulatory advice the domain needs

## CI/CD

Every change goes through the same pipeline: checks on every push, automatic deploys to non-production on every merge, and a manual, gated step to production. The pipeline is chosen with the stack at stage 10 and proven by the first slice, before any feature.

```mermaid
flowchart LR
  P["Push"] --> CI["CI checks · levels 1 to 4"]
  CI --> PR["Pull request · preview deploy"]
  PR -->|"founder merges"| M["main"]
  M --> S["Staging, demo or sandbox · automatic"]
  S --> G1{"Gate 1: · release check says go"}
  G1 --> G2{"Gate 2: · founder approves"}
  G2 --> PROD["Production · tagged release"]
```

Everything up to staging is automatic. Production needs both a go from the release check and your approval.

**Decided at stage 10, as `D-` decisions:**

- CI platform (default: GitHub Actions) and which checks are required
- the environments and what each one may hold
- hosting and deploy targets, with regions
- where secrets live and who holds them
- how releases are tagged and how to roll back
- how database migrations run

**Environments**

| Environment | Deployed when | Data | Used for |
| --- | --- | --- | --- |
| Preview | Every pull request | Synthetic only | Founder review, screenshots, accessibility checks |
| Staging, demo or sandbox | Every merge to `main` | Synthetic or test networks | Demos, design partners, the release check |
| Production | Manual promotion: release check says go and the founder approves | Real | Customers |

**Pipeline rules**

- **Required checks:** levels 1 to 4 of the quality section must pass before a merge.
- **Branch protection:** make those checks required on `main`. Some GitHub plans don't allow this on private repositories; then it's a founder decision to upgrade or accept advisory checks.
- **Secrets:** stored in the CI platform and the host, never in the repo, and scanned on every push. Only the founder adds production secrets.
- **Migrations:** forward-only. They run in the deploy step before the new version starts, with a backup taken first in production.
- **Releases:** every production promotion gets a version tag. The changelog is built from commit messages, which carry story IDs.
- **Rollback:** redeploy the previous tag. Risky features ship behind a flag so they can be turned off without a deploy.
- **Nightly:** the full evaluation suites, dependency updates and security scanning.

**How CI/CD grows by phase**

| Phase | Pipeline |
| --- | --- |
| D. Build and prove | CI on every push; preview and staging deploy automatically; nightly evaluation |
| E. Launch | Production environment added with a manual gate, monitoring, alerts and tested rollback |
| F. Grow | Faster release cadence, feature flags, usage and error dashboards |
| G. Scale | Gradual rollouts, automatic rollback when service targets slip, separate pipelines per service if the architecture splits |

## Engineering standards

These practices are adapted from Anthropic, Google, Microsoft, DORA, SLSA and OWASP, and sized for a startup. Each one enters at the stage where it starts to pay off, so nothing is built before it's needed.

**Using Claude efficiently** (from day 0)

- **`CLAUDE.md` plus AGENTS.md stay under 200 lines combined, because an imported file loads too.** CI fails above that. Conventions for one area go in path-scoped rules or a `CLAUDE.md` in that subdirectory, which load only when Claude works there.
- **Rules that keep being broken become hooks or CI checks.** Written instructions can be ignored; checks can't.
- **Subagents protect context.** Use them for searches across 10 or more files, for 3 or more independent pieces of work, and for independent reviews. They return a summary, not every file read. They use more tokens in total, so never use them for simple tasks.
- **Tests run for the changed area first** (`make test-area AREA=…`). The full suite runs in CI.
- **The prompt cache stays warm.** Choose the model at the start of a session. Don't edit `CLAUDE.md` or switch models partway through.
- **The product's own AI calls** cache their long system prompts, and run evaluations and other non-urgent work through the Batch API at half price. The two discounts stack.

**Delivery** (from stage 13)

- **Five DORA metrics in the weekly review:**
  - deployment frequency
  - change lead time
  - change failure rate
  - failed-deployment recovery time
  - deployment rework rate
- **Small pull requests:** one change that does one thing. The governance check warns above 400 changed lines, not counting generated files.
- **Merges within one business day.** No merge may lower code health.

**Security**

| Practice | Stage | Output |
| --- | --- | --- |
| Threat model (STRIDE) with a data-flow diagram, updated whenever a feature changes it | 10, a gate | `docs/security/threat-model.md` |
| Least-privilege permissions for agents and tools; "the AI proposes, the rules decide" for any action with consequences | 10 | Constitution rules |
| Pinned dependencies, automated updates, a bill of materials for each release | 16 | CI jobs |
| Signed build provenance (SLSA level 2) from the hosted CI | 16 | Release artifacts |
| AI risks from OWASP's Top 10 for AI applications: prompt injection, excessive agency, unbounded consumption | 10 and 21 | Evaluation suites; rate limits and spending caps per customer |
| Claude Code: least-privilege tool permissions, no production secrets in development sessions | Day 0 | `.claude/settings.json` |

**Reliability and scale**

| Practice | Stage | Output |
| --- | --- | --- |
| Scale-ready defaults: stateless app servers, idempotent APIs, background work on queues, connection pooling, every query scoped to its customer | 10 | Constitution rules |
| Well-Architected review across the six pillars: operational excellence, security, reliability, performance, cost, sustainability | 10, then quarterly from 27 | Review notes, `D-` decisions |
| Service targets (SLOs) for latency, errors and availability, with an error budget (1 minus the target) | 21 | `docs/operations/slo.md` |
| Error-budget policy: ship while within budget; work only on reliability when it's spent | 21 | Policy in the same file |
| Alerts on what users feel, not on server internals | 21 | Monitoring setup |
| Restore test, load test at expected volume, recovery time and data-loss targets | 21 | Test reports |
| Blameless postmortems, each one recorded as a decision with follow-up stories | 22 onwards | Postmortem notes |

**Performance and cost**

- **Speed budgets:** a p95 latency per key endpoint, checked in CI, with no regressions allowed.
- **Measure before optimising.** Integration tests flag repeated queries (N+1).
- **Unit economics:** cost per customer or per transaction, including AI tokens and hosting, reviewed monthly, with budget alerts.

## Live views

Artifacts are views of the repo, regenerated from it, and each one shows the commit it came from. Edits happen in the repo; comments on a view become pull requests.

| Content | Artifact type | Source in the repo |
| --- | --- | --- |
| The whole company on one page: overview, business documents, progress trace, roadmap, scope and journey, team and board, agent activity, decisions, approvals, costs | The startup dashboard at `pm.<domain>`, behind a login; a Claude page as the backup | `tools/build_dashboard.py`: the repo and GitHub |
| Roadmap, stage progress, blockers, decisions waiting, CI health; traceability from source models to tested code, completion by function, initiatives | Data (dashboard) | Roadmap `--json`, `status.md`, registers, tools/build\_traceability.py |
| Decision registers, filterable by status and age | Inside the Data dashboard | `founder/decisions.md`, `specs/*/decisions.md` |
| Business docs: context, brand, protocol, status | Docs, read-only mirrors with a "Generated from … at …" banner | `founder/*.md` |
| Metrics after launch | Data (dashboard) on live connectors | Product analytics, billing |
| Design system | Design System | `design/tokens.json`, components |
| Mockups and prototypes | Design | Screen specs |
| Operating model, journey, brainstorms | Whiteboard (a thinking space; conclusions go to the repo) | None |
| Investor or partner pitch | Slides, built when needed | Business docs and dashboards |

**How the views stay live:**

1. Generators write data files to the repo, for example `tools/build_roadmap.py --json`.
2. `founder/artifacts.md` records each view's ID, type, sources and last published commit.
3. The `publish-views` skill republishes only the views whose sources changed, and stops if none did.
4. Publishing runs where artifact tools exist: the Monday scheduled task, after the weekly review. Handoffs never publish; they only note which views are out of date. There is one progress view (the Data dashboard, which replaces any older roadmap page) and one team view.

### The startup dashboard

One page shows the whole company, with twelve tabs: **Overview** (four tiles: needs you, agents working, runway and AI spend; what's left to set up; what needs you; your journey through the 7 phases; your AI team with the latest activity; the goals), **Needs you** (everything waiting on you, in one list), **Goals** (the company goal, each objective with its key results, progress, trend, owner and linked slices and tickets), **Documents** (business, product and technical), **Progress trace** (stories to criteria to tested code), **Roadmap** (counts of slices, tickets, decisions and stuck work; a Gantt timeline of phases, stages and slices with planned and actual dates; slices, blockers, decisions waiting), **Scope and journey** (the full stage ladder with every gate and its evidence, and the epics), **Team and board** (heartbeats, budgets, tickets, advisors, memos, and a record per agent), **Agent activity** (the last 14 days, what the roles did and said to each other from the activity log, open tickets and recent merges), **Decisions**, **Approvals inbox** and **Costs** (money and runway, spend against budget, where the money went, a month-end forecast and the run log).

- **Built by `tools/build_dashboard.py`** from the repo (the same generators as the other views) and from GitHub (activity log, tickets, approval requests, cost log, merged pull requests). It is never a source: change things in the repo or on GitHub. If GitHub can't be reached, the repo tabs are still built and the page says what's missing.
- **Rebuilt on every merge to main and once a day** by the `dashboard` workflow. Agent runs and ticket activity don't rebuild it, because each rebuild is a deploy and hosts cap deploys (Vercel's free plan allows 100 a day across all your projects). A burst of merges makes at most two builds: one runs, and each newer merge replaces the one waiting behind it. The header says how long ago the page was built (in red after seven hours) and has a **Rebuild now** link to the workflow's page, where **Run workflow** starts one. It needs no server: GitHub Actions builds it, and Cloudflare Pages (the default) or Vercel serves it.
- **Live updates (Vercel).** On Vercel the GitHub half of the page (tickets, agent activity, approvals, costs, Needs you and runway) updates within about a minute, with no deploy and no Actions minutes. The deploy carries a small function, `/api/live` (`tools/dashboard_live.py`), that reads GitHub fresh; the open page asks it once a minute while it is visible, and redraws when something changed and you are idle for 20 seconds (until then the header offers **Show new GitHub data**). Vercel's cache keeps each answer for a minute, so GitHub is asked at most once a minute however many tabs are open. Documents, the roadmap and everything else from the repo still change on the next deploy, which every merge to main makes. To turn it on, once: create a fine-grained GitHub token for this repository only, with read-only **Issues** and **Pull requests** access (add read-only **Contents** too, so an agent shows green while a run without a ticket, such as planning or research, is going), and add it to the Vercel project (Settings, Environment Variables) as `S2S_GITHUB_TOKEN` for Production, then run **Rebuild now**. Until it is set, the header says live updates are off and why. The function only ever reads (it refuses any write), sits behind the same Vercel Authentication, and the deploy check fails if an anonymous visitor can get its answer. It fits Vercel's free plan: about 7,000 calls a month if the page is open four hours a day. Cloudflare Pages has no live half; its page keeps the daily rebuild.
- **Behind a login, or not at all.** On Cloudflare, the workflow deploys only when a Cloudflare Access application with a login policy covers both `pm.<domain>` and `<project>.pages.dev`; a policy for `everyone` or a `bypass` policy doesn't count. On Vercel, it deploys only when the Vercel project has `pm.<domain>` as a domain, serves nothing else, and has Vercel Authentication on **All Deployments**; Standard Protection leaves the production domain public, so it doesn't count. After each deploy it checks that an anonymous visitor gets the login page at every address; if not, the run fails loudly. Every text on the page is shown as text, so nothing an agent writes can run in your browser.
- **Needs you: one list.** Approvals waiting, roles stopped because their budget is spent (unless a budget request is already waiting), stuck work, decisions still Proposed or Open, and the founder items in `status.md`. Anything waiting 7 days or more is marked **overdue**, 30 days or more **escalated**; escalated comes first, then overdue, then what only you can unblock (approvals, budgets, stuck work, decisions, founder items), oldest first. The Overview shows the top five; the **Needs you** tab has them all, with counts by kind, a filter and the Approve and Reject buttons. The Approvals inbox stays as the approvals-only view.
- **Stuck work** is a claimed ticket with no update for 48 hours (`stale_hours` in `founder/dashboard.json`), or a role whose last run failed. Each links to the agent's record.
- **The last 14 days, as charts:** agent runs per day (worked, and the rest), the share of runs that worked out of those that had work, agent actions and merged pull requests. They are drawn in the page with no library; each bar's numbers are in its tooltip and in the chart's label for screen readers.
- **Your journey, on the Overview: the 7 phases and 30 stages at a glance.** One card per phase (A to G), each with its question in plain words ("Is the problem real?"), its stages as small cells, how many are passed and whether it is done, current (**You are here**) or ahead. Under the cards, the current phase's stages as steps, then the current stage: what "done" means (its gate), who leads it (from the playbook's Where column: `P 02` is Product, `P 00` is you with the chief of staff), what comes next, what blocks it (blocked agents, founder items, approvals and decisions waiting) and the agents on it now. An earlier stage that isn't passed or deferred is named in red. On a phone the phases stack as a list. Every card opens the full ladder.
- **The full stage ladder, in Scope and journey.** Every stage of `founder/playbook.md`, phase by phase, marked passed, current, deferred or not started, like a readiness ladder. A strip shows all 30 at a glance; under it each phase opens to its stages, each with its gate and the evidence in the playbook's Evidence column. Decision IDs in the evidence open Decisions, and repo files open Documents; the governance check fails on a decision ID that no register defines. A passed stage without evidence says so, and a stage before the current one that isn't passed or deferred shows as **Not passed**, so the page never shows more progress than the playbook records. Phases up to the current one start open; later ones start closed.
- **Goals, on the Overview and in their own tab.** The Overview shows the North Star and its progress, the current cycle, what's due (drafting or a cycle review) and each active objective's progress and pace. **Goals** shows the whole tree: the North Star, then every objective with each key result (start, now, target, progress, a trend line, the stage gate it proves, owner, last update), the initiatives under each key result with their open tickets, the slices and epics linked to the objective, and the open tickets that name no objective or no initiative. The portfolio shows each venture's North Star and active objectives too.
- **Pipelines: the non-code work toward the North Star.** Finding a co-founder, design partners and advisors, and raising a round, are tracked as pipelines. `founder/pipelines.json` (founder-owned) names each pipeline, its stages and, optionally, the objective and key result it feeds (`key_result`, `measure`: count or amount, `counts_from`: the first stage that counts, `target_amount` for a round). Each person or firm is one GitHub issue labelled `pipeline`, `pipeline:<id>` and `stage:<stage>`, with **Next**, **Due**, **Owner** and **Amount** lines in its body. `python tools/pipelines.py labels` makes the labels once; `add`, `move` (to a stage, or `lost`) and `next` change a card, or edit the issue on GitHub, including from the phone app. The Overview's **Next focus** card shows each pipeline's cards by stage and its most urgent next action (overdue first, then by due date, then cards with no next action), and **Pipelines** lists every card. On Vercel it is live: a moved card shows within a minute, and a pipeline that feeds a key result sets that key result's current value on the page, so its objective moves too. A closed card still counts once it reached the last stage. Keep names, firms and stages in the issues; never contact details. `check_governance` fails on a malformed file.
- **Your AI team, shown as agents.** The Overview has a strip with every role's avatar and status (green working on a ticket, red blocked, grey idle or heartbeat off) and the latest four things the agents did. **Team and board** opens with an org chart (you, Claude as chief of staff, the six roles, the advisory board) and one compact row per agent: its state, the ticket it's on, its next run, the share of graded runs that passed every check, and its spend against budget. A role whose heartbeat is off is drawn faded and dashed. `founder/team.md` sits at the bottom behind a **Source** disclosure. Agent activity shows the same avatars.
- **A record per agent.** Click an agent on the Overview or its row, for a diagram of how it runs (**Trigger**: its schedule, the autopilot and its budget; **Agent**: who it reports to and its ticket; **Output and grade**: its rubric and pass rate), each value labelled with the file or log it comes from. Then this month's runs: how many, how many worked, failed or found nothing to do, the share that worked out of the runs that had work, the typical run time, spend per day against the budget's even pace, cost per worked run, every run with its outcome, its checks score, ticket, objective, time, cost, model and a link to its session, and its tickets, activity and stories. The address (`#agent/engineer`) can be bookmarked.
- **Costs, four ways.** Spend per role against budget with each role's runs and success rate; spend by objective (from the ticket's `goal:` label), by model and by outcome; and the month-end spend at this month's daily burn, against the budgets.
- **Sort, filter and act from the page.** Click a column heading to sort; the longer tables have a search box and filters (role, status, gate, epic). Each approval waiting has **Approve**, **Revise** and **Reject**, and each agent **Pause** or **Resume**: they open the right issue on GitHub and copy the command for you to paste and send. You still post the reply from your own account, so the gate works exactly as before. The page itself never changes anything.
- **Search everything (⌘K, Ctrl+K or /).** Jump to any tab, agent, ticket, decision or item waiting on you by typing a few letters; arrows and Enter open it, tickets on GitHub.
- **In the tab bar, on every tab**, the day's numbers stay in view: the autopilot light (green and breathing when on, amber when today's run cap is used, grey when off), needs you, approvals, agents working and AI spend, each a link to its tab.
- **The Overview opens with the company goal** and a diagram of how the company runs: what starts work (the autopilot, schedules, approvals waiting), the AI team inside the repo (its skills, gates, budgets and registers) and what comes out (pull requests merged in 7 days, the share of graded runs that passed every check, decisions still open). Each box links to its tab.
- **An agent's record shows what it is made of**: under its diagram, cards for its model, access, skills, never-rules and what it asks you first, read from its agent file. Then its checks passed per day, its eval cases with each one's last result, and every run with its note. The commit in the header links to it on GitHub.
- **Your brand, if you want it.** Add a `theme` to `founder/dashboard.json` (the deploy gate) with `light` and `dark` maps of colour tokens from your brand palette, for example `{"light": {"paper": "#F3F3F1", "ink": "#18191B", "link": "#C2360F", "series": "#237A46", "miss": "#C2360F"}}`. `series` is the chart's measure and `miss` a missed check. Each mode is checked for contrast and colour-blind safety before it applies; one that fails is left out and the header says why.
- **Your logo.** Add `"logo": "<path to an .svg, .png or .webp in the repo>"`, and optionally `"logo_dark"` for dark grounds and `"icon"` for the browser tab, to the same file. The logo replaces the name at the top of the page. Each file must be at most 64 KB; one that can't be used is left out and the header says why.
- **Compact** in the header tightens panels and rows for a dense desktop read; the choice is remembered in this browser.
- **The Claude page is the backup.** `publish-views` publishes the same page as a private Claude page, so you can see it before hosting is set up, or if Cloudflare is down.

**Setting it up (once, about 15 minutes, by you):**

1. Put your domain on Cloudflare (the free plan is enough) and create a Cloudflare Pages project, for example `<startup>-pm`, with `pm.<domain>` as its custom domain.
2. In Cloudflare Zero Trust, add a self-hosted Access application for `pm.<domain>` and `<project>.pages.dev`, with an allow policy for your own email addresses (or your GitHub account).
3. Create an API token with **Cloudflare Pages: Edit** and **Access: Apps and Policies: Read**, and add it and your account ID as the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
4. Set `host` and `cloudflare_pages_project` in `founder/dashboard.json`, in a pull request (the `deploy` gate), and merge it. The next run deploys.

**Or on Vercel (about 10 minutes), if the venture already lives there:**

1. In Vercel, create a new project just for the dashboard, for example `<startup>-pm`, with no Git repository connected and the framework preset **Other**. Never reuse the app's own project: a deploy would replace the app, so the workflow refuses a project with a Git repository connected.
2. In that project's **Settings → Domains**, add `pm.<domain>` and set the DNS record Vercel shows.
3. In **Settings → Deployment Protection**, turn on **Vercel Authentication** and choose **All Deployments**. Don't add a Deployment Protection Exception for `pm.<domain>`, and don't share a bypass link; the check after each deploy fails if the page is public.
4. Create a token under **Account Settings → Tokens**, scoped to the team that owns the project, and add it as the repository secret `VERCEL_TOKEN`.
5. In `founder/dashboard.json`, set `provider` to `"vercel"`, `host`, `vercel_project`, and `vercel_team` (the team's slug, or empty for a personal account), in a pull request (the `deploy` gate), and merge it. The next run deploys.

**What Vercel costs.** Vercel Authentication on All Deployments, production custom domains included, has been free on every plan since Vercel's change in 2026 ([Vercel changelog](https://vercel.com/changelog/protect-production-deployments-for-free-on-every-plan)); before that it needed Pro with the $150 a month Advanced Deployment Protection add-on. A one-page dashboard rebuilt every few hours stays well inside the Hobby plan's limits, but Hobby is for non-commercial use, so a company dashboard belongs on Pro ($20 a month per member) if the venture isn't there already. Only people with access to the Vercel account or team can sign in, so on Hobby that is you. Password Protection is a shared password, not a login, so the workflow doesn't accept it. If your plan doesn't offer All Deployments, the workflow won't deploy and says why; use Cloudflare instead.

GitHub pauses scheduled workflows in a repo with no activity for 60 days; any push turns the scheduled rebuild back on.

### The portfolio

When you run several ventures, each keeps its own repo, its own team, its own gates and its own dashboard. The portfolio puts them side by side on one page, with four tabs: **Overview** (a card per venture: stage, slices, approvals waiting, decisions and founder items, tickets, spend against budget, and whether its data is current), **Needs you** (every approval waiting across the ventures, oldest first, with Approve and Reject buttons that open the request in its repo and copy the reply, plus decisions and founder items; tables sort and filter like the dashboard's), **Activity** (what each team did, and recent merges) and **Costs** (spend per venture and per role).

- **One repo holds it.** Pick one venture's repo, or a separate repo initialised with solo-to-scale, and list the others in its `founder/portfolio.json`. No ventures listed means no portfolio, and the `portfolio` workflow does nothing.
- **It reads summaries, never documents.** Each venture's `dashboard` workflow keeps a short summary as its `dashboard-data` artifact: counts, approvals waiting, the latest activity and spend. Business documents and memos never leave their repo. The portfolio reads the newest summary from each repo every six hours and runs none of the ventures' code. A venture it can't read is still listed, with the reason, and a summary older than `stale_hours` is marked stale.
- **Approvals stay where they are.** The portfolio only links to each request. You still reply `/approve` in that venture's repo, and only your own words there count.
- **Behind a login, like the dashboard.** The same `guard` and `verify` steps deploy it only when a Cloudflare Access login covers both its host and its `pages.dev` address, or, on Vercel, when its project has Vercel Authentication on All Deployments.

**Setting it up (once, about 10 minutes, by you):**

1. Upgrade every venture to solo-to-scale 1.5.0 or later, and let each one's `dashboard` workflow run once.
2. Create a fine-grained GitHub token with read-only **Actions** access to the venture repos, and add it to the portfolio repo as the secret `PORTFOLIO_TOKEN`.
3. In the portfolio repo, name the portfolio (`name`, for example your holding company) and list the ventures in `founder/portfolio.json` (`{"repo": "owner/name", "dashboard": "https://pm.<their domain>"}`), in a pull request (the `deploy` gate), and merge it. The overview is now built every six hours.
4. To serve it, for example at `portfolio.<domain>`, follow the dashboard's steps 1 to 3 with a second Pages project and an Access application covering both addresses, then set `host` and `cloudflare_pages_project` in `founder/portfolio.json`. On Vercel, follow the dashboard's Vercel steps with a second project, and set `provider`, `host`, `vercel_project` and `vercel_team` instead. Until then, `publish-views` shows it as a Claude page.
5. To switch both ways: each venture's name on the portfolio links to the `dashboard` address you gave it, and setting `portfolio_url` (and `portfolio_name`, to show the portfolio's name) in a venture's `founder/dashboard.json` puts a "← Portfolio" link at the top of its dashboard. To rename the portfolio, change `name` in `founder/portfolio.json`; to rename a venture, change `name` in its `founder/project.json` and run `upgrade`. If one Cloudflare Access team covers both, you sign in once for all of them.

### Production releases

Pull requests keep merging to main on green CI, so main always holds the latest finished work. Production is a separate branch, `production`, which the `release` workflow (`.github/workflows/deploy-release.yml`, `tools/release.py`) moves forward to main. It only fast-forwards, so production never holds work main lacks; it tags each release `release-YYYYMMDD-HHMM` and lists the pull requests it brings in the run's summary. It fails closed: a run by anyone but a founder in `founder/gates.json` (or the repo owner), a commit that isn't on main, or a `production` branch someone moved by hand releases nothing.

- **Batched (the default, for before launch).** Nothing reaches production until you open Actions, **release**, **Run workflow**. Everything merged since the last release goes out together. Running it is your deploy approval, so no `/approve` is needed. To release less than everything, give a commit on main.
- **Automatic (after launch, when changes are small).** Set the repository variable `S2S_AUTO_RELEASE` to `true` (Settings, Secrets and variables, Actions, Variables; only an admin can). Every merge to main is then released straight away. Unset it, or set it to anything else, to go back to batched releases.
- **Set up each production host once.** Point it at the `production` branch and turn off its builds of other branches, so merges and pull requests deploy nothing there. On Vercel: Settings, Git, Production Branch `production`, and in `vercel.json` `"git": {"deploymentEnabled": {"**": false, "production": true}}` (the deploy gate covers `vercel.json`). Render, Netlify and Cloudflare Pages have the same production-branch setting. Run the workflow once to create the branch.
- **Trade-offs.** Main and production differ between releases, so a change you can see in a pull request isn't live until the next release; check the release summary for what is. An urgent fix still goes through a pull request to main and then a release (give its commit to release only up to it). Pull request previews are off, so review a change from its CI checks and diff, or run it locally. The startup dashboard is internal and not part of this: it still deploys on every merge to main and once a day.

## Skills and plugins

Eight sources of skills cover the whole journey. The operating-system skills come from the solo-to-scale plugin, which the repo's settings enable, so every session has them.

| Source | Installed | Skills | Phases |
| --- | --- | --- | --- |
| Operating system | `solo-to-scale plugin, installed once per machine and account` | init, upgrade, doctor, handoff, claim, coordinate, heartbeat, gate, board-review, record-decision, weekly-review, okr-plan, release-check, publish-views, product-design, design-system | All |
| founder | Account plugin | validate-idea, user-interviews, persona-gen, competitor-matrix, pricing-strategy, product-brief, mvp-scope, go-to-market, landing-page, email-sequence, metrics-dashboard, pitch-deck, fundraise-prep | A, B, E, F |
| brand-skills | Account marketplace, plus repo via `npx skills add` | naming, brand-architecture, brand-identity, brand-guidelines, brand-audit | B, C |
| marketing | Account plugin | brand-review, competitive-brief, content-creation, campaign-plan, email-sequence, seo-audit, performance-report | B, E, F |
| Spec Kit | Repo `.claude/skills/speckit-*`, installed by init | specify, clarify, checklist, plan, constitution, tasks, analyze, implement, converge | C |
| Superpowers | Account plugin, enabled in repo settings | brainstorming, writing-plans, executing-plans, test-driven-development, systematic-debugging, requesting-code-review, receiving-code-review, verification-before-completion, finishing-a-development-branch | C, D |
| Built in | Always | impeccable, frontend-design, design-taste-frontend, emil-design-eng, docs, xlsx, pptx, pdf | C, D, E |
| Design | Recommended installs (see [docs/design.md](design.md)) | ui-ux-pro-max; Emil Kowalski's skills (animate, review-animations, improve-animations); app-store-screenshots for mobile apps | B to E |

Before relying on a plugin in Claude Code, start a session and ask it to list its skills. Being enabled on your account doesn't guarantee that a repo session loads it.

**Design: how we do what.** Which design skill leads at each stage, the design brief, the design gate before the build, component sources by stack, and the design skills to install are all in [docs/design.md](design.md), the single source.

**Considered and not used: claude-mem.** It stores automatic summaries of past sessions outside the repo, and adds context at the start of every session.

- **It would be a second memory.** The repo is the memory: `HANDOFF.md`, `status.md` and the registers hold only what was approved.
- **It would clash with the context guard's own start-of-session hook.**
- **It may not run in cloud sessions,** because it depends on a local install.
- **Its transcripts can contain tool output and secrets.**

If searching old sessions is ever needed, try it in a throwaway repo first.

## The AI team

A solo founder runs the company as CEO and board. Claude sits at the centre as the AI core, and six AI roles each own one function. Every role works through the repo, so its work is visible, reviewable and remembered. The idea of running agents as an organisation, with roles, goal chains, scheduled runs, budgets and a human board, is adapted from [Paperclip](https://github.com/paperclipai/paperclip), an MIT-licensed project.

| Role | Owns | Main skills | Runs | Model | Needs the founder's approval for |
| --- | --- | --- | --- | --- | --- |
| **Founder** (CEO and board) | Goal, approvals, secrets, money, go-live | record-decision; merging pull requests; `/approve` on approval requests (`gate`) | Daily approvals; Monday review; quarterly objectives | Not an agent | Is the approval gate |
| **Claude** (AI core and chief of staff) | The operating system: briefs each role, keeps memory in the repo, weekly review, live views | weekly-review, okr-plan, handoff, publish-views, release-check | Every session start and end; Mondays; each cycle's end | Mid-tier | Nothing; it proposes |
| **Research and strategy** (01) | Evidence: interviews, competitors, pricing, positioning, business work outside software | founder: validate-idea, user-interviews, persona-gen, competitor-matrix, pricing-strategy | Each discovery sprint; monthly evidence review | Strongest for synthesis | Every `B-` decision |
| **Product manager** (02) | Models into specs: requirements, stories, screen specs; prepares decisions | Spec Kit: specify, clarify, checklist, analyze; product-design | Each stage; whenever a decision waits | Mid-tier | Scope and requirements |
| **Architect and security** (03) | Stack, architecture, data model, threat model; foundation, operations and audit epics | Spec Kit: plan, constitution; Superpowers: brainstorming | Stage 10; quarterly review | Strongest | Stack, architecture, threat model |
| **Engineers** (04) | Product build, one story group per session | Superpowers: writing-plans, test-driven-development, systematic-debugging, requesting-code-review | Each story group | Strongest for high-risk paths (money, security, data); mid-tier otherwise | Every merge |
| **QA and release** (05) | Evaluation suites, release check, design and accessibility review | release-check, verification-before-completion, impeccable | Nightly; before each release | Mid-tier | Go-live |
| **Growth** (06) | Brand, website, docs and SDK experience, content, launch | brand-skills, design-taste-frontend, founder: landing-page, go-to-market; marketing | Weekly; each launch | Mid-tier | Anything published or paid for |

**How the team works**

- **One role per session.** Each role has one source in the plugin, `roles/<role>.yaml`, holding its charter, skills, tools and model tier; it is generated into a Claude Code agent and a Codex agent. A session runs as one role.
- **Roles talk through the repo, not through chat.** Their channels are GitHub Issues, pull requests, the registers and `HANDOFF.md`.
- **Tickets with an atomic claim.** Each story group or ticket is one GitHub Issue. A session claims it before starting. The claim creates a `refs/claims/<n>` ref through the GitHub API, which fails if one exists, so two sessions racing for the same ticket can't both win.
- **Roles delegate through tickets (`coordinate`).** A role splits a goal into sub-tickets, one per role and outcome, each linked to its parent and ordered with "Blocked by". It hands a ticket to another role, marks blockers, and finishes with `done`, which closes it and unblocks every ticket that waited only on it. When the last sub-ticket closes, the parent gets a comment. The `tickets` workflow does the same when an issue closes any other way. Hand-offs name `role:<name>`, never `@<name>`, which would notify a real GitHub user.
- **Review before done.** A ticket can need a review by another role: the label `needs-review:<role>`, set by `tickets.py new --review <role>` or by the `review` map in `founder/gates.json` (new repos: QA reviews the engineer, product reviews growth). `done` is refused until that role's latest verdict is approved: `tickets.py review <n> --verdict approved|changes --by <role> --note "..."`. A role never reviews its own ticket, and every verdict goes in the activity log. Work reaches you already checked.
- **Chain of command.** Each role reports to one manager (`reports_to` in `roles/*.yaml`): the six roles report to the chief of staff, and the chief of staff reports to you. A stuck role runs `tickets.py escalate <n> --by <role> --why "..."`, which goes to its manager's queue first. Only the chief of staff escalates to you, and those show in your Needs you list. Agent cards show who each role reports to.
- **One activity log.** Every claim, hand-off, blocker and finish is a comment on the ticket and an entry in one issue labelled `activity-log`: who did what, and why. `python tools/tickets.py log` reads it; the weekly review summarises it. The log is a record, never an approval: agents' notes are quoted, so they can't read as your `/approve`.
- **The goal chain comes first.** Every issue and every session's first message starts with the chain: company goal → initiative → story → acceptance criteria. Each role knows why it's doing the work.
- **Each role wakes on its own schedule (`heartbeat`).** You turn a role's heartbeat on in `founder/heartbeats.json` and create one cloud scheduled task for it; `python tools/heartbeat.py plan` prints the schedule and the prompt. Each run checks the budget, takes a run lock so two runs of one role never overlap, resumes its claimed ticket or claims one ready ticket atomically, works it, then opens a pull request, hands off, blocks or asks for approval, and stops. With nothing ready it stops at once.
- **Autopilot: the team finds its own work and starts each other.** Turn it on with `"autopilot": {"enabled": true}` in `founder/heartbeats.json` (the budget gate) and add one repository secret, `CLAUDE_CODE_OAUTH_TOKEN` (run `claude setup-token`; it uses your Claude plan) or `ANTHROPIC_API_KEY`, with the Claude GitHub app installed on the repo. The `agents` workflow then checks on every ticket event and every three hours. (1) **Planning:** when the playbook's current stage or a live initiative in `founder/goals.json` has no open ticket labelled `stage:<n>` or `initiative:<id>`, or a key result has no initiative, the chief of staff gets one ticket labelled `autopilot-plan` that lists the gaps, and turns it into tickets for the right roles (`plan_every_hours` apart, default 24). (2) **Waking:** every role whose heartbeat is on and that has a ticket ready (its own claim to resume, or an unclaimed, unblocked one the plan gate allows) gets one Claude Code run in GitHub Actions, the `heartbeat` skill: one ticket, then stop. When runs end it checks again, so a handoff or a newly unblocked ticket starts the next role within minutes. (3) **Limits:** a role without a budget, over budget, paused or already running never starts; `max_runs_per_day` (default 12) caps all runs together and `max_parallel` (default 2) how many run at once; a run that stops early is recorded as failed. Founder gates are unchanged: deploys, spend, plans and decisions still wait for your `/approve`. `python tools/autopilot.py gaps` shows what it would plan, `due` who would start now.
- **Product management at the heart.** The product director (`product-director`, strongest tier) owns one ranked product backlog, `founder/product.json`: features, research, discovery and venture prep (fundraising, partnerships, legal groundwork), each scored RICE (reach x impact x confidence / effort) and tied to an objective. With its heartbeat on it gets the autopilot's planning tickets instead of the chief of staff: a weekly product review (the `product-cycle` skill, `review_every_days`) and the top three ready items with no ticket (label `pb:<PB-n>`, `tickets.py new --backlog PB-n`). It turns them into one ticket per role, and the six built-in roles and any hired role report to it; it escalates to the chief of staff, who alone speaks to the founder. The product manager (`product`) runs discovery, writes the specs and accepts shipped work. `python tools/product.py show` lists the backlog.
- **Hiring new roles.** Any role can propose a specialist the team lacks with the `propose-role` skill (a catalogue covers fundraising, business development, partnerships, design, compliance, data, marketing, customer success, an engineering lead and security). `python tools/roles.py propose` opens one `gate:hire` request carrying the whole role: mission, what it owns, its never rules (the standard ones always added), model tier, monthly budget, schedule and first task, hashed so it can't change after you read it. Your `/approve` is the only step: the next autopilot check gives the chief of staff a setup ticket, `roles.py setup` writes exactly that role into `founder/roles.json` and `founder/heartbeats.json`, and its pull request (`Approved-in: #<request>`) passes the founder-gates check without the label only when it adds exactly the approved role and nothing else gated. Once merged, the role gets its first ticket and runs on its heartbeat under every limit the others have.
- **Gate only what's crucial.** With the `plan` gate set to `allow` in `founder/gates.json`, multi-ticket plans start without waiting for you; hires, budgets, deploys and infrastructure, external messages, spending, decisions, pricing and legal still wait for your `/approve`.
- **GitHub Actions minutes.** In a private repo every job is billed in whole minutes (2,000 a month free on GitHub Free, 3,000 on Pro), and agent runs are most of it: each one is a job of up to an hour. To keep the bill down: agents' own ticket events and comments start nothing (a skipped job bills no minutes); the `agents` workflow checks for work every 30 minutes from 08:00 to 19:30 UTC, on a founder's own ticket activity or `/approve`, and right after each run, when it also refreshes needs-you once; needs-you also runs every three hours, the portfolio every six hours and the dashboard once a day (on Vercel its GitHub half is live without any workflow); and a burst of a founder's events makes at most two runs of each workflow, because each newer event replaces the run waiting in line. To stop GitHub ever charging, set the Actions spending limit to $0 under Settings, Billing and plans: workflows then pause when the free minutes run out, until the next month. The biggest lever is `max_runs_per_day` in `founder/heartbeats.json`. The next is running agents on your own machine (below). If GitHub stops workflows for a spending limit or a failed payment, fix it under Settings, Billing and plans; nothing in the repo changes.
- **Run the agents on your own PC, at no extra cost.** With the repository variable `S2S_AGENT_RUNNER` set to a [self-hosted runner](https://docs.github.com/en/actions/hosting-your-own-runners)'s label, every job of the `agents` workflow (the check, the runs and the follow-on check) runs on your machine and uses no Actions minutes, and the agents still sign in with your Claude plan, so nothing is billed per token. There the check also runs overnight, and a run may take up to four hours and 200 turns so it can finish its ticket. Setup, once: on Windows, run `powershell -ExecutionPolicy Bypass -File tools\runner\setup-windows.ps1` as administrator from the repo folder. It installs WSL with Ubuntu, registers three runners labelled `s2s-local` as their own user, starts them at every logon with WSL kept awake, turns off sleep while plugged in, and sets the variable once a runner is online. It asks for the registration token from Settings, Actions, Runners, New self-hosted runner, unless the gh CLI is signed in. On Linux or a small VM, run `sudo bash tools/runner/setup-wsl.sh --repo OWNER/NAME --token-stdin` and set the variable yourself. The trade-offs: the machine must be on and awake, and work queued while it is off starts when it is back; your Claude plan's usage limits become the ceiling, and runs that hit one stop until it resets; and only use a self-hosted runner on a private repo. `setup-windows.ps1 -Remove`, or unsetting the variable, goes back to GitHub's runners.
- **Needs you, by email.** Everything waiting on you (approvals, escalations, tickets blocked for a day, stuck work, budget stops, decisions, founder items) is on the dashboard's Needs you tab and in one issue labelled `needs-you`, assigned to you. The `needs-you` workflow mentions you in a comment there for each new item and once a day in a digest (`notify.digest_hour_utc` in `founder/dashboard.json`, default 7 UTC), and GitHub emails you each mention: no secret needed, as long as GitHub's notification settings send email for mentions (the default). For plain email as well, add the secrets `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `NOTIFY_EMAIL`.
- **No email per agent comment.** Routine agent updates (claims, handoffs, blocks, reviews logged, run costs) go into one rolling comment per issue per day, edited as entries arrive: GitHub emails watchers about a new comment, never about an edit. So the activity log, the cost log and each ticket send at most one email a day, and only Needs you mentions reach you for each new item. To get only those, set the repo to **Watch, Participating and @mentions** (or Custom) on GitHub.
- **A monthly AI budget per role, enforced.** Every run, and every interactive session's handoff, logs its AI usage cost in a monthly issue labelled `cost-log`, measured from the session transcript at API prices (or a flat estimate, marked as such). At 80% of the budget the log warns; at 100% the role stops until next month. It opens one budget request for you: `/approve` adds one more month's budget for this month. Raising the budget itself is the `budget` gate, because `founder/heartbeats.json` is a gated file.
- **A company AI budget on top.** `company.monthly_budget_usd` in `founder/heartbeats.json` caps all roles together, so seven role budgets can't add up to more than you meant. Every run checks both caps. At 80% of the total the cost log warns; at 100% every role stops, and one company budget request waits for your `/approve`.
- **Runway on the first screen.** Fill in `founder/finance.json` (cash and the date you read it, monthly revenue, fixed costs such as tools, hosting and ads, and one-off items by month). The Overview's Runway tile shows the months left; the Money panel at the top of Costs shows monthly revenue, net burn (fixed costs plus AI spend, the month-end forecast when there is one, minus revenue), runway in months (cash left after this month's one-offs, divided by net burn; red under six months) and AI spend as a share of costs. `python tools/finance.py show` prints the same; `check_governance` fails on a malformed file. Changing it is the `spend` gate.
- **Every run leaves a record (the run log).** The same cost entry records the run's outcome (`worked`, `no-work`, `blocked`, `approval` or `failed`), how long it took (from the run lock), the ticket and its objective, the model, and a link to the session or its transcript (https only). `python tools/heartbeat.py runs [--role engineer]` lists them with the success rate; `costs` adds the month-end forecast. The record is what agent scorecards and retries will be built on.
- **Every run is graded.** Each role has a rubric: 3 to 6 yes/no checks of what good work looks like (a pull request closes the ticket, every claim is sourced, ...). `heartbeat.py start` prints it; the agent grades its own output and records `end --checks 3/4`, naming any failed check in the note. A run passes when every check passed. The dashboard shows each agent's pass rate, the last score and the rubric itself, and `runs` adds a Checks column. Defaults live in `tools/heartbeat.py`; to change a role's checks, put a `rubric` list on the role in `founder/heartbeats.json` (the budget gate, like the rest of the file). Use the pass rate before raising a role's budget or changing its model. The pass rate per day is charted on Agent activity and each agent's page, and by role on Costs.
- **Evals before a model change.** An eval is a past ticket the role already got right, kept as `evals/<role>/<case>.md` (title, `Ticket: #n`, the task, a good result; see `evals/README.md`). Before changing a role's model, prompt or skills, re-run its cases on a throwaway branch and record each with `heartbeat.py end <role> --eval <case> --checks 3/4 --model <new>`. The agent's page shows each case's last result; eval runs count toward spend but not toward the pass rate.
- **Run notes.** `end --note "..."` keeps one line (up to 200 characters) with the run; the run log shows it, and its search finds it.
- **Next directions.** Everything deliberately left for later lives in `founder/next.md`, one row each: the version (`v1`, `v2`, ... or `always`), what, why it waits (exactly one of not possible, needs a credential, out of scope), how it would be done, and the decision that deferred it. `record-decision` adds the rows; the dashboard's Roadmap shows them as a version rail.
- **Running Paperclip itself waits until phase F or G,** when more than about five agents run on schedules at the same time. The role definitions and budgets carry over, because Paperclip can drive Claude Code agents.

**The advisory board**

Four AI advisors sit with the founder on the board. They advise and have no vote; the founder chairs and decides. Each one pulls in a different direction, so every significant decision is tested for reach, durability, real demand and regulatory risk.

| Advisor | Draws on | Asks | Pulls toward |
| --- | --- | --- | --- |
| **Growth advisor** (acquisition lens) | Frameworks Alex Hormozi has published on offers and lead generation: offer value, four lead channels, pricing on value, lifetime value against acquisition cost | Does this make the offer more valuable? Which channel brings the first 100 customers? What do we measure within 30 days? | Speed and reach |
| **Owner advisor** (long-term value lens) | Principles Warren Buffett has set out in Berkshire Hathaway's shareholder letters: circle of competence, margin of safety, moat, capital allocation, avoiding ruin, reputation | Is this within what we understand? Can we survive being wrong? Does it widen the moat? Is it the best use of the next pound or hour? | Durability |
| **Customer advisor** (demand lens) | Paul Graham's essays on making something people want; Rob Fitzpatrick's *The Mom Test*; Marty Cagan's four product risks (value, usability, feasibility, viability) | Who has this problem today, and what do they do about it now? What did customers do, not say? What can we put in front of 5 real users this week? | Evidence before building |
| **Risk and regulation advisor** (regulator's lens) | The role of a chief risk and compliance officer at a regulated business: regulatory perimeter, anti-money-laundering, data protection, contracts, AI rules, liability | Would this make us regulated? What would a regulator, a client's compliance team or an auditor ask to see? What's the worst headline? | Staying out of trouble |

- **When they're consulted:** only for significant decisions, and only the advisors that fit the decision. When a significant decision is proposed, `board-review` routes it to the right advisors before the founder decides; `record-decision` then records the outcome with the memos linked. Advisors read only a one-page decision brief, not the repo, so each review stays cheap. All four review the strategy quarterly.

  | Decision | Advisors |
  | --- | --- |
  | Pricing, positioning | Growth, owner, customer |
  | Scope, a new feature | Customer, risk |
  | Fundraising, large spend | Owner, growth |
  | Go-live, data, partners | Risk, customer |
  | Hiring | Owner |
  | Anything else hard to reverse | Owner, risk |
- **What each one writes:** a memo of at most 8 lines, giving its verdict (support, concerns or oppose), the biggest risk, what would change its mind, and one metric to watch. Claude summarises where they agree and disagree. The memos are kept in `founder/board/<decision ID>.md`.
- **Rules:**
  - Advisors are named by their lens, never as the real people.
  - No invented quotes and no claim of endorsement.
  - Frameworks are paraphrased, not copied.
  - No advisor names appear in anything public.
  - The risk advisor flags issues and is never legal advice; its main job is saying when to pay a real lawyer.
- **Later, add a B2B sales advisor** (founder-led enterprise selling, deal qualification, buying committees) once design-partner conversations start, at stage 20.
- **People still matter.** A regulated product needs a real compliance lawyer, and ideally an experienced operator as a human advisor. The AI board makes the time with them sharper.

**Live view:** the team view (`<Project> AI team`, registered in `founder/artifacts.md`) shows the founder, Claude and the six roles, every task with its owner, and the dependencies between them.

## Claude and Codex

The same system runs in both tools from one source.

| Part | Source | Claude Code | Codex |
| --- | --- | --- | --- |
| Instructions | `AGENTS.md` | `CLAUDE.md` imports it | Reads it directly |
| Skills | the solo-to-scale plugin (`SKILL.md` format) | Plugin skills | Plugin skills |
| Roles and advisors | `roles/*.yaml` in the plugin | Generated `.md` agents | Generated `.toml` agents |
| Hooks | shared scripts in the plugin | Context guard on percentage and tokens | Handoff triggered at `PreCompact`; `HANDOFF.md` re-read at `PostCompact` |

- **Claude runs the operating system:** the Claude Project, live views, docs and scheduled tasks are Claude features.
- **Either tool can build.** One tool per claimed issue, so their work never overlaps.
- **They can review each other's pull requests** as an optional CI job. A review from a different model family is the strongest guard against work grading itself.

## Efficiency rules

The system saves tokens mainly by keeping sessions short and by never redoing work. Its own overhead is about 5 to 10% of a typical stage (an estimate).

1. **Read narrowly.** Never read a whole file over 150 lines: use `grep -n`, then read only the line ranges needed. Use `git diff` and `git log` to see what changed.
2. **Load little.** `CLAUDE.md` plus AGENTS.md stay under 200 lines combined, enforced by CI. Area rules load only in their area. Project knowledge is at most 8 files. Skills load their `references/` only when needed. Enable only the plugins a repo needs: every enabled plugin's skill descriptions load into every session, so unrelated ones (social media, for example) are a steady cost.
3. **Size sessions by story group.** Each restart re-reads about 20 to 40k tokens, so avoid both tiny sessions and sessions past the warn limit.
4. **Match the handoff to the work.** A short close for small work; a full handoff only at a slice end or at the token limit.
5. **Stop early on quiet weeks.** The weekly review and `publish-views` stop when nothing has changed.
6. **Use the right model,** chosen at the start of the session so the prompt cache stays warm. The strongest model only where a mistake is expensive.
7. **Use subagents to protect context, not to save time.** Use them for searches across 10 or more files, 3 or more independent pieces of work, and independent reviews. Never for simple tasks.
8. **Test the changed area first.** Leave the full suite to CI.
9. **Turn repeated reminders into checks.** A rule Claude keeps breaking becomes a hook or a CI check.
10. **One copy of everything.** Duplicates cost tokens to read and to keep in step, and CI blocks them.
11. **The product's AI calls use caching and batching** wherever responses aren't needed immediately.
12. **Never save tokens on safety.** Security, tests and validation are never cut.

## The prompts

The solo-to-scale plugin builds and updates the system: init sets up a repo, and upgrade brings an older one up to date. The prompts below are its source material. Where they disagree with the plugin build prompt, the build prompt wins.

| Prompt | Run when | Builds |
| --- | --- | --- |
| `solo-to-scale-bootstrap-prompt.md` (v2) | Day 0, in a new or existing repo | Founder HQ, the 5 operating-system skills, context guard, governance check, Spec Kit and brand-skills install, plugin settings, live-view registry, Claude Project pack, scheduled-task prompts |
| `product-design-system-prompt.md` | Before stage 6, where product-design is first used; the design-system foundations are then set at stage 11 | `product-design` and `design-system` skills, `tokens.json`, `docs/design-system/`, screen workflow, accessibility and token checks |

The prompts live in the plugin repo under `sources/`. Improve them there, so every startup gets the change through `upgrade`.

**Open questions for each new startup:**

- the 4 context-guard limits
- which interfaces use React (this decides shadcn/ui and Tailwind)
- whether the business register is separate from a product register
- who reviews pull requests once the team grows

## Sources

- Anthropic: [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), [Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps), [How Claude remembers your project](https://code.claude.com/docs/en/memory), [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices), [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents), [Claude Code in large codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start), [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching), [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching), [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- Google: [SRE error budget policy](https://sre.google/workbook/error-budget-policy/), [Service level objectives](https://sre.google/sre-book/service-level-objectives/), [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), [Speed of code reviews](https://google.github.io/eng-practices/review/reviewer/speed.html)
- DORA: [Software delivery performance metrics](https://dora.dev/guides/dora-metrics/), [Research program](https://dora.dev/research/)
- Microsoft: [SDL practices](https://www.microsoft.com/en-us/securityengineering/sdl/practices), [SDL threat modelling](https://learn.microsoft.com/en-us/compliance/assurance/assurance-microsoft-security-development-lifecycle), [Azure Well-Architected pillars](https://learn.microsoft.com/en-us/azure/well-architected/pillars)
- AWS: [Well-Architected pillars](https://docs.aws.amazon.com/wellarchitected/2025-02-25/framework/the-pillars-of-the-framework.html)
- SLSA: [Security levels](https://slsa.dev/spec/v1.0/levels)
- OWASP: [Excessive agency](https://genai.owasp.org/llmrisk/llm06:2025-excessive-agency/), [Unbounded consumption](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/)
