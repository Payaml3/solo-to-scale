# Changelog

## v2.26.1 (2026-12-15)

- **The Windows voice stand-up setup no longer stops at whisper.cpp.** When the newest whisper.cpp release had no Windows build yet, `setup-windows.ps1` found no file to download and failed in `Expand-Archive`. It now looks through the last ten releases for the build it needs, and falls back to a known release (v1.7.6) when GitHub's list can't be read.
- **Running the setup again is quick.** It finds Ollama in its usual folder even when this window's PATH doesn't have it yet, and skips the model download when `ollama list` already has it; Python, whisper.cpp, Piper and the voices were already skipped when present.

## v2.26.0 (2026-12-15)

- **The daily stand-up is now a voice meeting on your own PC, with open-source models only.** No GitHub Actions and no paid API: Whisper (whisper.cpp) hears you, a local model in Ollama (gemma3:4b, gemma3:12b with an NVIDIA GPU) thinks for the team and the board, and Piper gives every member its own voice, in Persian or English. New `tools/meeting/` (`server.py` and `room.html`, standard library only; `engine.py` runs the order of speakers; `avatars.py`), set up once with `setup-windows.ps1` or `setup.sh`, which also opens the room every working morning, waiting for your Start.
- **A real meeting.** Talk and pause, and the member you named answers first; speak at any time to interrupt. The chair runs the agenda (each member's work, each blocker, each advisor's point, what waits on you) and closes within `standup.minutes` (30 by default). A turn prepared but never played is taken back, so nothing counts as said that you didn't hear.
- **A portrait for every member.** Each AI agent and board advisor has its own drawn face; `founder/avatars/<seat>.png` (or .jpg, .webp, .svg) replaces it with a picture you choose.
- **You approve what comes out of it.** Proposed tickets are created only when you tick them after the meeting; Save puts the minutes on GitHub as one closed `standup` issue, which the dashboard's Meeting room tab shows.
- **Retired:** the Actions-based text stand-up from v2.25.0 (the `standup` workflow and skill). `upgrade` lists `.github/workflows/standup.yml` for deletion.

## v2.25.0 (2026-12-15)

- **A daily stand-up with your AI team and the board.** Each working morning the new `standup` workflow opens a meeting room (an issue labelled `standup`) with an agenda built from the tickets and the board guidance, with no model call. Only your own `/standup start` (the dashboard's **Start meeting** button) starts it: one Claude Code session with the chief of staff in the chair, for at most 30 minutes (`standup.minutes` in `founder/heartbeats.json`), stopped at that time whatever happens. The chair gives each agent's report and each advisor's view, reads what you write after every item and answers it first, and turns each blocker into a ticket, an unblock or a decision for you; then it posts the minutes and closes the room. `/standup skip` drops a day and `/standup end` closes a meeting early. New `standup` skill and `tools/standup.py` (`propose`, `due`, `begin`, `say`, `listen`, `act`, `end`, `finish`, `show`).
- **The Meeting room tab.** The dashboard shows the room like a video call: seats for you, every agent and every advisor, who spoke and who is speaking, a countdown, the conversation, what was settled and the agenda, with Start, Skip, End and a box to speak. During a meeting it redraws in place every few seconds from `/api/live?part=meeting` (cached 5 seconds, two or three GitHub reads); the Overview shows today's meeting at the top.
- **No email or Actions flood from a meeting.** Members' words go into one rolling comment that is edited, and your messages in a stand-up room no longer start the needs-you or tickets workflows.

## v2.24.4 (2026-12-04)

- **No email per agent comment.** Every activity-log entry, run cost and ticket update was a new issue comment, and GitHub emails each new comment to everyone watching the repo or the issue: dozens of emails a day. `tickets.py` now adds routine entries to one rolling comment per issue per day (`<!-- s2s:roll YYYY-MM-DD -->`) and edits it, and GitHub never emails an edit; `heartbeat.py` does the same for the cost log. A short lock (`refs/s2s-roll/<n>`, cleared after 2 minutes if a writer crashed) stops two agents from overwriting each other, and if the lock or the edit fails the entry goes in a new comment, so nothing is lost. Each entry keeps its own time (`at`), and the dashboard, `tickets.py log` and the budgets read rolling and old one-entry comments alike. Needs you mentions, reviews and escalations still post new comments, so what needs you still emails you.

## v2.24.3 (2026-12-03)

- **A running agent shows green.** Green used to mean "holds a ticket", so a run with no ticket (the product director planning, research, the product review) stayed grey while it worked. The dashboard now also reads each role's run lock (`refs/heartbeats/<role>`, taken by `heartbeat.py start` and freed by `end`) and shows that agent as working, with "Running now, started 5m ago". On Vercel's live updates this needs read-only **Contents** access on `S2S_GITHUB_TOKEN`; without it, the next rebuild shows it.

## v2.24.2 (2026-12-03)

- **Fix: agent runs on your own PC failed at "Install Claude Code".** The runners share one home folder, so two agents starting together downloaded Claude Code over each other and every attempt failed its checksum. On a self-hosted runner the agents workflow now installs Claude Code once, under a lock, and every run reuses it.
- **Fix: agent runs stopped at once with "Credit balance is too low".** With both `CLAUDE_CODE_OAUTH_TOKEN` and `ANTHROPIC_API_KEY` set, Claude Code used the API key, which bills a separate API credit balance. Your Claude plan's token now wins; the API key is used only when there is no token.

## v2.24.1 (2026-12-03)

- **An agent run that errors before its first turn says why.** The Claude action hides its output, so a run that stopped in under a second (an expired `CLAUDE_CODE_OAUTH_TOKEN`, a usage limit, a model your plan lacks) showed only `is_error: true`. The agents workflow now prints the run's error message, next to the list of refused tools.

## v2.24.0 (2026-12-03)

- **The product backlog on the dashboard.** A new **Backlog** tab lists every item in `founder/product.json` ranked by RICE score, with its status, kind, owner, objective and ticket, and the Overview gains a **Product backlog** card with the top five open items and when the backlog was last reviewed.
- **Fix: agent runs on your own PC stopped at "Install Bun".** The Claude action needs `unzip`, which a fresh Ubuntu in WSL lacks. `setup-wsl.sh` now installs it; on a runner already set up, run `sudo apt-get install -y unzip` once in WSL.
- **The dashboard names the product director.** It shows as "Product director" (PD) next to the AI coordinator on the team graph and every agent list, instead of a name made from its id at the end of the list.

## v2.23.0 (2026-12-03)

- **A product director at the heart of the team.** A new built-in role, `product-director` (strongest tier), owns one ranked product backlog, `founder/product.json`: features, research, discovery and venture prep such as fundraising and partnerships, each scored RICE and tied to an objective. While its heartbeat is on, the autopilot's planning tickets go to it instead of the chief of staff, the six built-in roles report to it, and it escalates to the chief of staff. The autopilot now also plans a weekly product review and the top three ready backlog items that no ticket covers (`pb:<PB-n>`). New `product-cycle` skill and `tools/product.py` (`check`, `show`, `next`, `add`, `move`, `score`, `reviewed`); `tickets.py new --backlog PB-n`. The product manager now runs discovery and accepts shipped work as well as writing specs.
- **Agents propose new roles; your /approve sets them up.** Any role can propose a specialist the team lacks with the new `propose-role` skill and its catalogue (fundraising, business development, partnerships, design, compliance, data, marketing, customer success, engineering lead, security). `tools/roles.py propose` opens one `gate:hire` request carrying the whole role, its budget and its first task, hashed into the Scope line. After your `/approve`, each autopilot check gives the chief of staff a setup ticket; `roles.py setup` writes exactly that role into `founder/roles.json` and `founder/heartbeats.json`, and `approval.py pr` passes its pull request (`Approved-in: #<n>`) without the founder-approved label only when it adds exactly the approved role and changes nothing else gated. Once merged, the role gets its first ticket and runs under the same budgets, run cap, pause and gates as every other role. Hired roles are read from `founder/roles.json`, so tickets, heartbeats, the autopilot and the dashboard know them; `check_governance` validates both new files.
- The hire gate's paths now include `founder/roles.json`. Set the `plan` gate to `allow` to let plans start without waiting for you while every crucial gate stays on.

## v2.22.1 (2026-12-03)

- **Fix: the Windows runner setup stopped at "wslpath".** `wsl -- <command>` runs the command through a shell, which removed the backslashes from the script's Windows path. `setup-windows.ps1` now builds the `/mnt/...` path itself and starts the Linux half with `wsl --exec`.

## v2.22.0 (2026-12-03)

- **Run the AI team on your own PC.** With the repository variable `S2S_AGENT_RUNNER` set, every job of the `agents` workflow now runs on your self-hosted runner, the work check and the follow-on check as well as the agent runs, so agent work uses no Actions minutes at all. The agents still sign in with your Claude plan. On your runner the check also runs overnight (a second schedule that skips on GitHub's runners), and a run gets four hours and 200 turns instead of one hour and 80, so it can finish its ticket; `autopilot.py finish` knows the longer limit.
- **One-time setup scripts.** `tools/runner/setup-windows.ps1` installs WSL with Ubuntu, registers three runners labelled `s2s-local`, starts them hidden at every logon and keeps WSL awake, turns off sleep while plugged in, and sets the variable once a runner shows online (`-Remove` undoes it). `tools/runner/setup-wsl.sh` does the Linux half and also works on its own on Ubuntu or Debian, with a systemd unit. The registration token goes in on standard input, and the runner download is checked against its published SHA-256. The handbook, "Run the agents on your own PC", has the steps and the trade-offs.

## v2.21.0 (2026-12-02)

- **The board guides the next stages.** The advisory board's standing advice now lives in `founder/board/guidance.json`: readiness ladders (such as TRL and CRL, with the current and next level and what proves each), the phases ahead with their dates and gates, the assumptions with their plan, actual, "adjust if" line and lever, the next actions in order, and each advisor lens's question and watch metric. The Overview gains a **Board guidance** card (both ladders, the current gate with days left and checks met, and the board's next step) and a **Board guidance** tab shows the lot. A gate check, action or watch metric can name a metric (`pipeline:<id>`, `pipeline:<id>@<stage>`, `kr:<O1.1>`, `north-star`, `finance:runway_months`), so pipeline counts and runway move live and key results at each build. A current gate within 21 days and not met, or an assumption past its line, goes to Needs you.
- **New `board-guide` skill.** It writes the guidance from a board brief (saved unchanged in `founder/board/`) and refreshes it through the four lenses in every weekly review and when a phase ends; a change comes as a PR the founder merges. New `tools/guidance.py` (`check`, `show`).

## v2.20.0 (2026-12-02)

- **Pipelines for the non-code objectives.** A co-founder, design partners, advisors and a funding round are now tracked on the dashboard: `founder/pipelines.json` names each pipeline and its stages, and each person or firm is one GitHub issue (`pipeline`, `pipeline:<id>`, `stage:<stage>`, with Next, Due, Owner and Amount lines). The Overview gains a **Next focus** card (cards by stage and the most urgent next action per pipeline, overdue first) and a **Pipelines** tab lists every card. It rides the live GitHub half, so a moved card shows within a minute with no deploy or Actions minutes, and a pipeline can feed a key result (a count, or an amount such as money committed) so its objective moves as cards move. New `tools/pipelines.py` (`check`, `show`, `labels`, `add`, `move`, `next`); `check_governance` checks the file.

## v2.19.0 (2026-12-02)

- **A live dashboard on Vercel.** The GitHub half of the page (tickets, agent activity, approvals, costs, Needs you, runway) now updates within about a minute, without a deploy or any Actions minutes. The deploy carries a small function, `/api/live` (`tools/dashboard_live.py`), that reads GitHub with a read-only token, `S2S_GITHUB_TOKEN`, which the founder adds to the Vercel project. The open page asks it once a minute while visible and redraws when something changed and the reader is idle; Vercel's cache keeps each answer a minute, so GitHub is asked at most once a minute. The function refuses any write, sits behind the same Vercel Authentication, and the deploy check now also fails if an anonymous visitor gets its answer. The handbook, "Live updates", has the one-time setup.
- **A daily rebuild.** With the GitHub half live, the dashboard workflow's schedule drops from every six hours to once a day; merges to main still deploy straight away.
- `tools/tickets.py` and `tools/approval.py` can read GitHub over HTTPS where the gh CLI isn't installed (`S2S_GH_HTTP=1`, GET only).

## v2.18.0 (2026-11-27)

- **Far fewer deploys.** The dashboard now rebuilds, and so deploys, only on a merge to main, every six hours and from its Rebuild now link. Agent runs and ticket activity no longer rebuild it, because hosts cap deploys (Vercel's free plan allows 100 a day across all projects) and the agents' activity was using them up. The header turns red after seven hours instead of four.
- **Batched production releases.** A new `release` workflow (`deploy-release.yml`, `tools/release.py`) moves a `production` branch forward to main, fast-forward only, tags the release and lists the pull requests it brings. Before launch it runs only when a founder starts it, so main keeps collecting merged work and everything goes to production together. After launch, the repository variable `S2S_AUTO_RELEASE=true` releases every merge straight away. Point each production host at `production` and turn off its other-branch builds; the handbook, "Production releases", has the steps for Vercel.

## v2.17.0 (2026-11-27)

- **Wake an agent from the dashboard.** Each agent's page has a **Wake now** button. It opens the agent-controls issue and copies `/wake <role>`; post it and the `agents` workflow starts a check within a minute instead of at the next 30-minute poll, outside the working day too. `/wake all` wakes every role.
- **A wake skips the autopilot's own waits, never the founder's limits.** A woken role runs even with nothing ready, inside its one-hour idle wait or a stalled ticket's retry cooldown, and goes first under the daily run cap. It never lifts a pause, turns a heartbeat on, adds budget or passes the cap. The run it starts spends the wake, and a wake nothing acted on is dropped after two hours. Only the founder's own comment counts, so the page holds no GitHub token. The agent shows "starting: you woke it" until its run ends.

## v2.16.0 (2026-11-27)

- **Each startup's dashboard can show its logo.** Optional `logo`, `logo_dark` and `icon` in `founder/dashboard.json` (behind the deploy gate) name an SVG, PNG or WebP in the repo, for example the files in the brand folder. The logo replaces the name at the top of the page, with the dark-ground version in dark mode, and `icon` becomes the browser-tab icon.
- **Safe by construction.** `tools/theme.py` embeds each file as a data: URI, the only images the page's security policy allows, and an SVG shown as an image never runs scripts. A path outside the repo, a file over 64 KB or a file that isn't the image its name says is left out, and the header says why. Logos stay out of the portfolio summary.

## v2.15.1 (2026-11-27)

- **Fewer emails from the team.** Claiming a ticket no longer comments on it. The `claimed` label and the `refs/claims/<n>` lock carry the claim, so duplicate claims are still refused, and the claim is still written to the activity log. A heartbeat run now leaves one comment on its ticket, the done, hand-off or release note.

## v2.15.0 (2026-11-26)

- **Each startup's dashboard can wear its own brand.** An optional `theme` block in `founder/dashboard.json` (founder-owned, behind the deploy gate) sets the page's colour tokens for light and dark from the palette in `founder/brand.md`: ground, surfaces, ink, accent, links, and the chart's measure (`series`) and miss (`miss`). Tokens left out keep the plugin's values.
- **A theme can't make the page unreadable.** `tools/theme.py` checks each mode before it applies: text contrast 4.5:1, chart marks 3:1, chart colours in the lightness band, and the measure and the miss told apart under protan, deutan and tritan colour blindness (ΔE ≥ 8, the same numbers as the dataviz validator). A mode that fails is left out, and the page header says why.

## v2.14.1 (2026-11-26)

A review of the dashboard with the dataviz and design-engineering skills.

- **Charts that colour-blind readers can read.** Green beside red failed the palette validator (ΔE 5.1 for deuteranopia). Charts now draw the measure in a new `series` blue, the rest in grey and a missed check in red; both modes pass. Spend per day no longer uses the status orange.
- **Charts rebuilt to the mark rules.** Columns are HTML, at most 24px wide, with a 4px rounded top, a square foot and 2px gaps. Two-part charts carry a legend instead of "(green: worked)" in the title. Each day is a full-height hover, tap and keyboard target whose label gives its numbers. A chart with no data says so, and "Show the numbers" opens the same 14 days as a table. The redundant "runs that worked" rate chart is gone.
- **Interaction details.** The search palette opens with no animation, since it is opened from the keyboard. Hover styles are gated to real pointers. The new Overview pieces scale slightly when pressed. Big numbers use proportional figures.

## v2.14.0 (2026-11-26)

- **How the company runs, on the Overview.** The page opens with the company goal, then one diagram: what starts work (the autopilot, schedules, approvals waiting), the AI team inside the repo (skills, gates, budgets, registers) and what comes out (pull requests merged in 7 days, graded runs that passed every check, decisions still open). Each box links to its tab.
- **What each agent is made of.** Under an agent's diagram, attached cards show its model (the autopilot's choice and the model guidance), its access, its skills, its never-rules and what it asks you first, read from its agent file.
- **Evals.** `evals/<role>/<case>.md` keeps past tickets with a known-good result (`evals/README.md` explains it; `upgrade` adds the README). Re-run them before changing a role's model with `heartbeat.py end --eval <case> --checks p/t`; the agent's page shows each case's last result, and eval runs stay out of the pass rate.
- **Pass-rate charts.** Graded runs per day (green passed every check, red missed one) on Agent activity and each agent's page, and a Checks passed by role table on Costs.
- **Run notes.** The `end --note` line is now kept in the run record and shown, and searchable, in every run log.
- **Stats in the tab bar.** The day's numbers moved from under the header into the sticky tab bar, on every tab, led by an autopilot light that breathes when the autopilot is on (still under reduced motion).

## v2.13.0 (2026-11-26)

- **Every agent run is graded.** Each role has a rubric of 3 to 6 yes/no checks (defaults in `tools/heartbeat.py`; a `rubric` list on the role in `founder/heartbeats.json` replaces them). `heartbeat.py start` prints it, and `end --checks 3/4` records the score; a run passes when every check passed. `runs` gains a Checks column and the pass rate, and the dashboard shows both. Forged or malformed scores in the cost log are ignored.
- **Next directions.** A new founder-owned register, `founder/next.md`: everything left for later, by version (`v1`, `v2`, ... `always`), with exactly one reason (not possible, needs a credential, out of scope) and how it would be done. `record-decision` files deferrals there; the Roadmap shows it as a version rail. `upgrade` adds the file.
- **Team and board, redesigned.** One compact row per agent (state, ticket, next run, checks passed, spend) replaces the seven long cards and the duplicate table; roles that are off are drawn as ghosts; `founder/team.md` moves behind a Source disclosure. An agent's record opens with a diagram of how it runs, Trigger → Agent → Output and grade, each value labelled with its source file.
- **Faster to move around.** ⌘K (Ctrl+K or /) searches tabs, agents, tickets, decisions and Needs you; a one-line strip keeps needs you, approvals, agents working and AI spend in view on every inner tab; a Compact density toggle; an Open button on every Needs you row; the header's commit links to GitHub; hovering an agent on the team hub brings it forward; panel heads carry a count on the right.
- **Skills.** `gate`: anything that leaves the repo carries the exact ready-to-send draft, so `/approve` is the last step. `init` and `doctor`: what the founder must fetch comes up front, as one table. `heartbeat`: after two failures on a step, drop one rung (docs, manual route, known-good example, then block) instead of looping.

## v2.12.5 (2026-11-26)

- **Agents' own activity costs no Actions minutes.** Every ticket event and comment an agent made started the `agents`, `dashboard` and `needs-you` workflows, and each check billed at least a whole minute: about 750 billed runs in three days on one busy repo. Now only a person's activity starts them (a founder's ticket event, or an `/approve` or `/resume` comment for the agents); agents' events skip the job, and a skipped job bills nothing. Instead, the `agents` workflow checks for work every 30 minutes from 08:00 to 19:30 UTC (24 checks a day, about 720 minutes a month at most), and after each run it checks again and refreshes the dashboard and needs-you once. The daily run cap and founder gates are unchanged.
- **A newer push cancels the older check.** `governance` and `founder-gates` cancel a superseded run on the same pull request.

## v2.12.4 (2026-11-25)

- **A burst of ticket events costs two runs, not dozens.** The 30-second sleep-and-cancel debounce still billed a minute for every event: opening ten tickets with their labels made about 30 events, and each started the `agents`, `dashboard` and `needs-you` workflows, so about 90 billed minutes. The three workflows now queue instead: one run starts at once, and each newer event replaces the run waiting behind it, which never starts and costs nothing. A burst now makes at most two runs of each, and nothing sleeps.

## v2.12.3 (2026-11-25)

- **The doctor stops crying wolf.** "Dashboard build" now judges the last run that actually ran: a skipped run (an agent's comment) or a cancelled one (a newer run took over) no longer shows as broken. With the autopilot on, "Heartbeat runs" only lists a quiet role that has an open ticket; a role with nothing to do isn't started, so it isn't a setup problem.

## v2.12.2 (2026-11-25)

- **The team shows why an agent is waiting.** An agent with a ready ticket now reads "queued for the next run", or "waiting: run cap" once today's `autopilot.max_runs_per_day` runs are used, instead of "idle". The team headline and "Blocking this stage" say when the cap is used and that the agents start again at midnight UTC.
- **A run is counted once.** `autopilot.py finish` no longer records a second, empty run when the agent logged its cost with a wrong session link, which used up the daily cap early.

## v2.12.1 (2026-11-25)

- **Agents can run the tests.** In a uv project (`uv.lock`), the `agents` workflow now installs the project's dependencies before the run, so an agent runs the tests and linters before it hands off instead of leaving them for CI.

## v2.12.0 (2026-11-25)

- **Fewer GitHub Actions minutes.** In a private repo every job is billed in whole minutes, and the hourly checks alone (agents, dashboard, needs-you, portfolio) used about 2,900 a month, more than GitHub Free includes. The scheduled checks now run every three hours (the portfolio every six); ticket events and handoffs still start work straight away. Event debounces wait 30 seconds instead of 45 or 60, so most event runs bill one minute instead of two. Agents' own comments no longer rebuild the dashboard, and the dashboard's and needs-you's concurrency groups moved onto the job, so a skipped run never cancels one that was waiting. The needs-you daily digest goes out on the first run at or after `digest_hour_utc`. The dashboard header turns red after four hours instead of two; a portfolio marks a summary stale after 8 hours by default.
- **Agents can run on your own machine.** Set the repository variable `S2S_AGENT_RUNNER` to a self-hosted runner's label and the `agents` workflow's runs go there, using no Actions minutes. Unset, nothing changes. The handbook's new "GitHub Actions minutes" note lists the levers.
- **Plugin CI** cancels a superseded run on the same branch.

## v2.11.4 (2026-11-24)

- **Agent runs can use their tools.** Runs stopped at their first command when the action refused it. The run step now lists the tools a heartbeat needs (`--allowedTools`: Bash, file reads and edits, search, skills, subagents). A new step after each run prints only the names of any refused tools, so a refusal can be seen without exposing the run's output.

## v2.11.3 (2026-11-24)

- **No more run loops.** A ticket blocked on the founder kept starting its role every minute: the run released it, so it looked ready again, and runs that never started a heartbeat weren't counted. Now the autopilot skips escalated tickets, waits 6 hours before retrying a ticket whose last run ended blocked or failed, waits an hour after a run that found nothing to do, and counts every run toward `max_runs_per_day` (`finish` records a run that never started a heartbeat).

## v2.11.2 (2026-11-24)

- **A handoff starts the next role.** The `agents` workflow's runs that follow a handoff are started by the repo's own automation (the GitHub Actions bot, or the Claude app when an agent labels a ticket), and the Claude action refused to run for bots. The run step now sets `allowed_bots: "github-actions,claude"`. The prompt still comes only from `tools/autopilot.py due`, never from the event's text, so no one else can steer a run.

## v2.11.1 (2026-11-24)

Fixes from the autopilot's first run.

- **Plans no longer stall.** When the plan gate is on and a planning ticket's sub-tickets exist but nobody asked the founder to approve the plan, the autopilot asks once, as the chief of staff, so it lands in Needs you and your email. The planning ticket now says to run `tickets.py plan` before finishing.
- **Big decisions reach the founder with the board's advice.** `board-review` now ends by requesting the gate with the board summary's path, and the `gate` skill sends significant decisions to the board first, so the founder decides in Needs you (and by email) with the advisors' memos in front of them.
- **The goal-tree and key-result gaps can be covered.** An open ticket labelled `goal-tree` (or `kr:O1.2`) covers that gap, as `stage:<n>` and `initiative:<id>` already did; the planning ticket says each gap's key is the label that covers it.

## v2.11.0 (2026-11-24)

The AI team works toward the goals on its own, and tells you when it needs you.

- **Autopilot.** With `"autopilot": {"enabled": true}` in `founder/heartbeats.json` and the `CLAUDE_CODE_OAUTH_TOKEN` (or `ANTHROPIC_API_KEY`) secret, the new `agents` workflow starts agents itself. On every ticket event and every hour, `tools/autopilot.py due` gives the chief of staff a planning ticket (`autopilot-plan`) when the current stage's gate, a live initiative or a key result has no open ticket, and starts one Claude Code run (the `heartbeat` skill) for each role with a ticket ready. When runs end it checks again, so a handoff starts the next role straight away. Heartbeat on, budget left, not paused, one run per role and `max_runs_per_day` still apply; founder gates are unchanged.
- **`tickets.py new --stage N`** labels work `stage:N` (inherited by sub-tickets), so the autopilot knows a stage is covered.
- **Needs you, by email.** The new `needs-you` workflow keeps one issue labelled `needs-you` current and assigned to you, and mentions you for each new item and in a daily digest, so GitHub emails you; no secret needed. Optional plain email through SMTP secrets.
- **Blocked tickets in Needs you:** a ticket blocked with no update for a day now shows there, on the dashboard and in the email.
- `doctor` checks the two new workflows, their labels, and that the autopilot has its secret.
- Existing repos get the workflows and tools with `upgrade`; the autopilot stays off until you turn it on.

## v2.10.0 (2026-11-24)

The AI team moves up the Overview and comes alive.

- **A live team hub,** right under the six numbers: the AI coordinator in the middle and the other agents around it, each a hexagon with a spark so it reads as an AI agent. Dots travel along a link while that agent works with the AI coordinator; a blocked agent's dots run red towards the hub; handoffs between agents in the last 2 days show as curved chords with their own dots; agents whose heartbeat is off sit faded. Every node opens its agent page. On a phone the hub uses a tall layout.
- **Clearer agent names on the dashboard.** "Chief of staff" is now the **AI coordinator**, and every role is named "<job> agent" (Research agent, QA agent). Avatars are rounded squares with a spark instead of circles, so the team reads as AI, not people. Role ids such as `chief-of-staff` are unchanged, so tickets, labels and heartbeats keep working; the team table shows the id next to the name.
- **Right now,** beside the hub: each busy agent's ticket, working or blocked, and the latest handoffs.
- **Order:** numbers, AI team, Needs you beside Goals this cycle, Delivery, journey.
- Reduced motion stops the dots and halos; colour and line style still show each agent's state.

## v2.9.0 (2026-11-24)

The Overview is rebuilt around what a founder checks every day: metrics, progress and goals first, and nothing that changes only weekly at the top.

- **Six daily numbers**, each opening its tab: Needs you, North Star (value, target, progress), This cycle (objectives' progress against the time gone, how many are on track), Build completion (criteria done, stories done, share tested), Shipped in the last 7 days (merged PRs against the week before, agent run success, a 14-day sparkline) and Runway or AI spend (with the month-end forecast). A tile turns red only when it needs action.
- **Needs you beside Goals this cycle.** Each objective's bar has a tick for the time gone in the cycle, so ahead or behind shows at a glance.
- **Delivery,** a new panel: the slice being built, slices done, open, blocked and quiet tickets, agents working, and 14-day charts of merges and agent runs.
- **The journey and the team move below**, because they change weekly. The separate Goals panel, the Agents working tile and the latest-actions list left the Overview; they remain in their tabs.
- **Charts** draw a hairline for quiet days, so a 14-day chart always reads as 14 days.
- The order and the reasoning are in `DESIGN-BRIEF.md` and `DESIGN.md`. Existing repos get the new Overview with `upgrade`.

## v2.8.0 (2026-11-24)

A design pass on the dashboard and the portfolio with the design skills from v2.4.0: a scored review, layout and accessibility fixes, and motion with a job.

- **The review** is in `DESIGN-BRIEF.md`: each dimension scored 0 to 10 before and after, with the advice taken from UI/UX Pro Max and Emil Kowalski's skills. Everything that scored under 8 was fixed.
- **Layout and UX.** On desktop the tabs are a sidebar on the left, so every tab is visible at once; on phones and tablets they stay a strip along the top. The theme switch moved from a floating pill over the content into the header, with a sun or moon icon. On a phone, goal rows stack instead of squeezing to one word a line, and the tab strip fades at an edge that has more tabs. Goal bars follow their pace: green achieved, ink on track, amber behind (they were amber whenever a goal was short of 100%).
- **Accessibility.** The light `todo` grey is now `#6e6e6e` (5:1 on white; it was 3.3:1, under AA). Focus rings on document groups, cards and the document list. No more weight-700 text or uppercase labels, as `DESIGN.md` says.
- **Motion,** only `transform` and `opacity`, with a strong ease-out: the tab underline slides, a tab's content fades up as it opens, progress bars fill once, pressables scale on press, the toast rises in, and a working agent's status dot breathes. Hover effects only with a mouse. Reduced motion keeps short fades and drops the rest.
- **`DESIGN.md`** gains motion tokens and a Motion section. Existing repos get the new pages with `upgrade`.

## v2.7.0 (2026-11-24)

The goal tree: a North Star, short OKR cycles and initiatives, so every ticket traces back to one number.

- **Four layers in `founder/goals.json`.** The **North Star** (`goal` plus a measurable `north_star`: metric, unit, baseline, target, current, by), **cycles** (`C1`, `C2` with start and end dates: 6 weeks before product-market fit, then quarters), **objectives** with 2 to 4 **key results** each (now with `"cycle": "C1"`, and an optional `"stage": N` for the playbook gate a key result proves before launch), and **initiatives** (`I1`: the key actions and epics, each linked to one key result, with an owner, a status and an optional epic). Existing files keep working: every new field is optional.
- **Tickets link to initiatives.** `tickets.py new --initiative I1` adds the labels `initiative:I1` and its objective's `goal:O1`; sub-tickets inherit both. Once the active objectives have initiatives, a ticket that names none is refused.
- **`okr-plan`, a new skill.** Once the business model (stage 3) is approved, the chief of staff drafts the whole tree from the business model, the investment case or plan and the playbook, scores it, and opens one PR. `goals.json` is behind the `decision` gate, so the founder approves it by merging. It's refined at stage 5, and at each cycle's end it scores the cycle and drafts the next. A worked example is in `references/goals-example.md`.
- **`tools/goals.py`:** `show` prints the tree with `due:` (draft after stage 3, review at a cycle's end) and `advice:` lines (more than 3 objectives, a key result count outside 2 to 4, an objective with no initiatives). `cycle` adds the next 6-week cycle. `update north-star --value N` records the North Star. `check` covers the new layers.
- **The Goals tab shows the whole tree:** North Star with progress, the current cycle, then each objective's key results with the stage gate they prove, the initiatives under each, and each initiative's open tickets. The Overview's Goals panel adds the North Star and what's due. Pace uses the cycle's dates. The portfolio summary carries the North Star.
- **The playbook** (new repos) says when the goal tree is drafted, at stages 3 and 5. Existing repos keep their playbook (it is founder-owned); `okr-plan` works either way.
- **Docs:** the handbook's goals section is rewritten as "Goals: North Star, OKRs and initiatives", with a diagram; the cadence adds the cycle review; the chief of staff owns `okr-plan`.
- **Tests:** 6 new, covering the tree, the new checks, when drafting and reviews are due, the cycle and North Star commands, tickets naming initiatives, and the tree on the page.

## v2.6.0 (2026-11-24)

A Gantt chart on the dashboard's Roadmap tab.

- **Timeline panel** on Roadmap, under the counts: phases A to G with their stages, then the slices, as bars over time. A dashed box is the plan, a solid bar is what happened (green done, amber in progress, red past its target), with a line for today. Each phase bar spans its stages. Hover a bar for its dates. It works in both themes; on a phone the labels stay put and the chart scrolls sideways, opening on today.
- **Planned dates** come from optional `Start` and `Target` columns in `founder/playbook.md` and `start` and `target` on each slice in `founder/slices.json` (YYYY-MM-DD). Nothing is required: undated items are left out and the panel says how to add dates.
- **Actual dates** come from git: the commit that first moved a stage or slice to in progress, and the one that moved it to done. The dashboard workflow now checks out full history so it can read them. Existing repos get both with `upgrade`.
- **Tests:** 2 new: planned and actual dates from a repo's history, and a build without git.

## v2.5.0 (2026-11-24)

The Overview shows the journey from zero to scale simply, and keeps only what a founder checks every day.

- **Your journey, on the Overview.** The 7 phases as 7 cards, each with its question in plain words ("Is the problem real?", "What do we sell, and to whom?"), its stages as cells, how many are passed, and whether it is done, current (**You are here**) or ahead. Under them, the current phase's stages as steps, then the current stage: what "done" means, who leads it, what comes next, what blocks it and which agents are on it now. On a phone the phases stack as a list. Every card opens the full ladder.
- **Who leads a stage** comes from the playbook's Where column: `P 02` or `Code 04` is that role, `P 00` is you with the chief of staff. The roadmap data now carries `where` for each stage.
- **A shorter Overview.** Four tiles (needs you, agents working, runway, AI spend), each opening its tab; the top five of Needs you; your journey; your AI team with the latest four activities; the goals.
- **Moved, not removed.** The full stage ladder with gates and evidence is now in Scope and journey (it replaces the plain phase list there). Money is at the top of Costs. The last 14 days and recent merges are in Agent activity. Slices done, open tickets, decisions waiting and stuck work are tiles on Roadmap. The "This stage" panel is folded into the journey.
- **Tests:** 1 new: the Overview's order and contents, where each moved panel went, and the Where column reaching the page.

## v2.4.0 (2026-11-24)

The design gate: product design is finished and approved before any code.

- **Stage 9 is now Product design.** Once the product model (stage 5) and MVP scope (stage 7) are approved, `product-design` acts as the product designer and writes `docs/design/brief.md` (new template). The brief covers 3 to 5 reference products (Mobbin, Refero, Land-book, Httpster, Component Gallery), the look to follow (a company's DESIGN.md from awesome-design-md, adapted to the brand, or our own), the key flows, and where components come from for the stack. The founder approves it as a `D-` decision. The screen specs are written at the same stage, as before.
- **Stage 11 writes `DESIGN.md`** next to `tokens.json`, following the brief.
- **Enforced in CI.** `check_governance` fails a branch that moves stage 13 or later to Current or Passed unless stages 9 and 11 are Passed and `DESIGN.md` and `docs/design/brief.md` exist. Repos that were already building, or that adopt the playbook while building, get a warning instead.
- **Design tools across the journey:** reference products for the prototype at stage 6; Magic UI or Aceternity UI sections for the website at stage 18 when it uses React. The handbook's stage table and "The design gate" section cover all of this.
- **Existing repos:** the playbook is founder-owned, so `upgrade` doesn't rename stage 9. Rename it and update its gate by hand to pick up the new wording. The gate itself checks stage numbers, so it works either way.
- **`docs/design.md`: how we do design, in one place.** It covers the journey stage by stage, the design brief, the gate, component sources by stack, who leads when, the rules that always hold, and the design skills. The handbook's design sections moved there and the handbook points to it.
- **Design skills chosen.** `ui-ux-pro-max` gives industry rules and palette and type options for the brief, as advice only. Emil Kowalski's skills cover motion and polish at build and QA. `app-store-screenshots` is for mobile apps at launch, run outside the product repo. The built-in `frontend-design`, `impeccable`, `design-taste-frontend` and `emil-design-eng` keep their roles. All are recommended installs, none bundled. gstack was considered and not used: it overlaps with our roles, hooks and gates. Its 0-to-10 design review idea now scores the brief: everything under 8 is fixed before approval.
- **Tests:** 2 new: the gate blocking and then allowing the build, and the warning for a repo that was already building.

## v2.3.0 (2026-11-24)

A new look for the dashboard and the portfolio, written down in `DESIGN.md`.

- **`DESIGN.md`** at the repo root: the design system for the generated pages, in the DESIGN.md format agents read. It starts from the Vercel analysis in VoltAgent/awesome-design-md (MIT) and adapts it to a dense dashboard: our own name, system fonts (the page's security policy blocks web fonts), a real dark theme and status colours.
- **The pages follow it.** Near-white (or black) canvas, hairline cards with a soft stacked shadow, ink as the only accent, tighter headings and large tabular numbers, mono for build lines and tags, tinted status pills, a translucent sticky tab bar, and tables with a header band and row hover. Same layout, data and behaviour. Existing repos get it with `upgrade`.
- **Contrast fixes in dark mode:** text on filled status colours (the Needs you count, passed stage marks) and the founder's avatar now stay readable.
- **Design references in `design-system`:** at stage 11, each proposed direction may start from a company's DESIGN.md in awesome-design-md, and the chosen one becomes the venture's own `DESIGN.md`. The handbook says which component libraries fit which stack (shadcn/ui, 21st.dev, Magic UI and Aceternity UI need React; Uiverse is plain CSS).
- **CI:** the drift check fails if a colour in `DESIGN.md` and the pages' CSS disagree, in either theme.

## v2.2.0 (2026-11-24)

The venture stage, as a ladder on the Overview.

- **Venture stage panel.** Every stage of `founder/playbook.md`, phase by phase (A to G), marked passed, current, deferred or not started, like a readiness ladder. A strip shows all stages at a glance; each phase opens to its stages with the gate and the evidence that it was met. Phases up to the current one start open. It sits right under Needs you, above This stage.
- **Honest by construction.** A passed stage with no evidence says so. A stage before the current one that isn't Passed or Deferred shows as **Not passed** in red, so the page never shows more progress than the playbook records.
- **An Evidence column in the playbook** (new repos): decision IDs, files or links. Decision IDs open Decisions and repo files open Documents. Existing repos keep their playbook (it is founder-owned); add the column by hand, between Gate and Status, and the ladder picks it up. Until then it says the evidence isn't recorded. `weekly-review` names the evidence when it proposes a stage as Passed or Deferred.
- **Fixed:** This stage and Scope and journey only counted stages marked "done" as finished; they now count Passed and Deferred, the playbook's own words.
- **Tests:** 1 new: the ladder's data with evidence, hostile evidence text staying text, and an older playbook without the column.

## v2.1.0 (2026-11-23)

Vercel as a second home for the dashboard and the portfolio. Cloudflare stays the default.

- **`provider` in `founder/dashboard.json`** (and `founder/portfolio.json`): `"cloudflare"` (the default) or `"vercel"`, with `vercel_project` and `vercel_team` (a team slug or `team_` id; empty for a personal account). The only new secret is `VERCEL_TOKEN`.
- **Still behind a login, or not at all.** On Vercel, `guard` deploys only when the project has the host as a domain, has no Git repository connected (so a deploy can never replace the app itself), and has Vercel Authentication on All Deployments. Standard Protection leaves the production domain public, so it doesn't count, and a shared password doesn't either. `verify` then checks every domain of the project, plus `<project>.vercel.app`, as an anonymous visitor, and fails the run if any serves the page.
- **The workflows** deploy with the Vercel CLI (pinned) when the guard says so, using the project and account ids the guard read, and keep the Cloudflare step for everyone else.
- **The doctor** checks the Vercel setup: a known provider, a well-formed project and team, and `VERCEL_TOKEN` set.
- **Cost:** Vercel Authentication on All Deployments is free on every plan since Vercel's 2026 change; a company dashboard belongs on Pro ($20 a month per member) because Hobby is for non-commercial use. The handbook has the details.
- **Docs:** the handbook ("The startup dashboard": the Vercel setup steps and cost; "The portfolio") and the README.
- **Tests:** 6 new: Vercel without a token or with a bad provider, the guard failing closed (no login, previews only, Standard Protection, wrong domain, the app's own project, injected ids, the API refusing), a deploy allowed with team scope, verify across every domain, both workflows gated on the guard, and the doctor's Vercel check.

## v2.0.0 (2026-11-23)

Slice 12 of `ROADMAP-V2.md`: money. This completes v2.0 (slices 6 to 12).

- **Runway on the first screen.** A new founder-owned `founder/finance.json` (the `spend` gate) holds cash and its date, monthly revenue, fixed costs (tools, hosting, ads) and one-off items by month. The Overview's new Money panel shows monthly revenue, net burn, runway in months (red under six) and AI spend as a share of costs. AI spend is the cost log's month-end forecast, or the month so far. `tools/finance.py show` prints the same and `finance.py check` validates the file; `check_governance` fails on a malformed one. The portfolio summary carries MRR, net burn and runway.
- **A company-wide AI budget.** `company.monthly_budget_usd` in `founder/heartbeats.json` caps all roles together. Every `heartbeat.py start` checks it as well as the role's cap, and prints both. The 80% warning and the 100% stop apply to the total: at 100% every role stops and one company budget request (scope `heartbeat:company:<month>`) waits for the founder's `/approve`, which adds one more month's company budget. `heartbeat.py costs` shows the total against it. The Costs tab gets a company budget bar, and a spent company budget joins Needs you.
- **The doctor** checks that `founder/finance.json` is behind the `spend` gate, and `--repair` adds it. `upgrade` writes an empty `finance.json` into existing repos.
- **Docs:** the handbook (repository map, budgets, runway) and the `heartbeat` skill.
- **Tests:** 4 new: runway, burn, one-offs and AI share; an empty, profitable or malformed finance file; the company cap's warning, stop, single request and approval; and money and the company budget on the page.

## v1.14.0 (2026-11-23)

Slice 11 of `ROADMAP-V2.md`: review before approval and a chain of command.

- **Review before done.** A ticket can need a review by another role, shown by the label `needs-review:<role>`. `tickets.py new --review <role>` sets it, or the new `review` map in `founder/gates.json` does it per role (new repos: QA reviews the engineer, product reviews growth; `--review none` skips it). `tickets.py review <n> --verdict approved|changes --by <role> --note "..."` records a verdict on the ticket and in the activity log. `done` is refused until the reviewer's latest verdict is approved, and a role can never review its own ticket. `queue` lists the reviews waiting for a role.
- **Chain of command.** Every team role has `reports_to` in `roles/*.yaml` (the six roles report to the chief of staff, and the chief of staff to the founder), and each agent file gains a "Reports to" section. `tickets.py escalate <n> --by <role> --why "..."` labels the ticket `escalated-to:<manager>`, comments and logs it; the manager's `queue` shows it. Only the chief of staff escalates to the founder.
- **The dashboard:** escalations to you join the Needs you list, right after approvals, with their own tile. Agent cards show who each role reports to, and an agent's tickets show review and escalation state.
- **Not yet:** the CI gate check doesn't read review verdicts on gated pull requests; the founder's `founder-approved` label stays the only gate there.
- **Docs:** the handbook and the `coordinate` skill.
- **Tests:** 6 new: the review flow with changes then approval, no self-review and `--review none`, escalation up the chain, reviews in the queue, escalations and review state on the page, and `reports_to` agreeing with the tickets tool.

## v1.13.0 (2026-11-23)

Slice 10 of `ROADMAP-V2.md`: governance 2, control from the phone.

- **`/revise <what to change>`** on any approval request. The role changes the work and runs `approval.py resubmit <n> --note "..."`, and the request waits for the founder again on the same issue. A resubmission only moves a request from "revision" back to "waiting", never to approved. `check` exits 7 on a revision and prints the founder's note.
- **Pause and resume any agent.** One issue labelled `agent-controls` (`control.py issue` creates it) takes the founder's `/pause <role> [reason]`, `/pause all`, `/resume <role>` and `/resume all`. `heartbeat.py start` stops a paused role before it takes a lock or a ticket, and stops it too when the controls can't be read. Pausing is never gated. Resuming a budget-stopped role still needs the budget approval. `control.py status` lists the pauses.
- **Plan approval before execution.** A new `plan` gate (on in new repos; add it to `founder/gates.json` to turn it on elsewhere). `tickets.py plan <parent> --by <role>` asks the founder to approve the parent's sub-tickets as one plan. Until then none can be claimed, and a sub-ticket added later needs the new plan approved.
- **Approval reminders and expiry.** An approval waiting 3 days is overdue on the dashboard, and its last week shows "expires in N days". `approval.py expire`, run by the weekly review, closes requests unanswered for 14 days as not approved, and their roles re-plan.
- **More actions from the page.** Approvals get a **Revise** button next to Approve and Reject. Each agent card and record gets **Pause** or **Resume**, which opens the agent-controls issue and copies the command. Paused agents show as "paused by you", with the reason. Reassigning a ticket from the page waits for a later slice: hand-offs stay with the roles (`tickets.py handoff`).
- **The doctor** also checks for the `agent-controls` label.
- **Docs:** the handbook, and the `gate`, `coordinate` and `weekly-review` skills.
- **Tests:** 6 new: revise and resubmit, resubmit and expire through the commands, pause and resume from the founder only, a paused role never starting, the plan gate including a changed plan, and pauses and reminders on the page.

## v1.12.0 (2026-11-23)

Slice 9 of `ROADMAP-V2.md`: one "Needs you" inbox, stuck work, charts and a fresher page.

- **Needs you, in one list.** Approvals waiting, budget stops (unless a budget request is already waiting), stuck work, decisions still Proposed or Open, and the founder items from `status.md`. Overdue at 7 days, escalated at 30. The order is escalated, then overdue, then what only the founder can unblock, oldest first. The Overview shows the top eight. A new **Needs you** tab has them all, with counts by kind, a filter, Approve and Reject, and a count on the tab. The Approvals inbox stays.
- **Stuck work.** A claimed ticket with no update for 48 hours (`stale_hours` in `founder/dashboard.json`) or a role whose last run failed. Each links to the agent's record.
- **Metric cards and 14-day charts** on the Overview: needs you and overdue, stuck, then agent runs per day (worked and the rest), success rate per day, agent actions and merged pull requests. They are inline SVG with each day's numbers in a tooltip and the label. The run history reads last month's cost log too, so the chart spans a month change.
- **Freshness.** The header says how long ago the page was built (red after two hours) and links **Rebuild now** to the workflow page.
- **Faster refresh.** The `dashboard` workflow also runs on issue events and new comments, after a one-minute wait, and a newer event cancels a build still waiting. An approval you just sent shows within a few minutes, not an hour.
- **The portfolio summary** gains the counts by kind, the overdue count and the stuck count.
- **Tests:** 2 new: the inbox's order, escalation, budget stops, stuck tickets and failed runs, the threshold setting and the 14-day trend. The second checks the page and the workflow triggers.

## v1.11.0 (2026-11-23)

Slice 8 of `ROADMAP-V2.md`: the run log and a page per agent.

- **Every run leaves a record.** `heartbeat.py end` takes `--outcome` (worked, no-work, blocked, approval, failed; it defaults to worked with a ticket and no-work without), `--session` (an https link to the session or its transcript; `S2S_SESSION_URL` works too) and `--model`. It also records how long the run took, from the run lock, and the ticket's objective. All of it goes into the cost entry the run already writes, so old entries still count.
- **`heartbeat.py runs [--role R]`** lists the month's run log with the success rate: worked, out of the runs that had work. `costs` adds the month-end spend at this month's daily burn.
- **A record per agent on the dashboard.** Open it from the Overview's team strip, from a card in Team and board, or at `#agent/<role>`. It shows runs and outcomes, success rate, median run time, spend against budget, spend per day against the budget's even pace (drawn in the page, with no library), cost per worked run, and every run with a link to its session. Its tickets, activity and stories are there too.
- **Costs, four ways.** The Costs tab has spend by objective, by model and by outcome. It also shows the month-end forecast against the budgets, runs and success rate per role, and the run log with outcome, time, objective, model and session. Spend by epic waits until tickets carry their epic.
- **Untrusted by default.** Malformed entries, unknown outcomes and negative times are dropped. A session link is kept only if it is https.
- **Docs:** handbook, and the `heartbeat` and `handoff` skills.
- **Tests:** 3 new: the run record and `runs`, the stats and forecast, and the dashboard's groups, forecast and agent page.

## v1.10.0 (2026-11-23)

Slice 7 of `ROADMAP-V2.md`: quick start and the doctor.

- **The doctor (`tools/doctor.py` and the `doctor` skill):** one list of what's broken, what's still to do, what it couldn't check and what's fine, each with its fix and handbook section. It checks `project.json`, the workflows, that each founder file sits behind its gate, the company goal and objectives, a budget for every role whose heartbeat is on, the hosting secrets, the labels, a run in the last 72 hours from each enabled role, and the last dashboard build. `--offline` checks the repo only; `--json` for tools; exit 1 while anything is broken.
- **`--repair`** fixes what's safe: an empty `goals.json`, gate paths for the founder files, missing labels. The skill does it on a branch and opens a PR for the founder to merge. Goals, budgets and secrets stay the founder's.
- **Secrets are checked, never read.** The `dashboard` workflow passes only whether each secret is set; locally the doctor reads the secret names from the GitHub API. The workflow gains `actions: read`.
- **The Setup card** at the top of the dashboard's Overview lists what's broken and left to do. A failing check shows as unknown and never breaks the build.
- **Session start** adds one line while setup is unfinished, pointing to the doctor skill.
- **Quick start in `init`:** the name and the company goal, then defaults for the rest, listed in the plan. The goal is written into `founder/goals.json`. Init then offers three starter tickets and opens them only on the founder's yes.
- **Docs:** the handbook's Day 0 setup covers the quick start and the doctor; README counts fifteen skills.
- **Tests:** 10 new: a fresh repo's findings, repair, roles without budgets, hosting secrets from the workflow and from the API, labels, runs and the dashboard build, GitHub down, the Setup card, a broken check, the session-start line and the goal written by init.

## v1.9.0 (2026-11-23)

Slice 6 of `ROADMAP-V2.md`: goals and key results, as data.

- **`founder/goals.json` (founder-owned, the `decision` gate):** one company goal, the quarter's objectives (`O1`, ...) with an owner, a quarter and a status, and 2 to 4 key results each (`O1.1`, ...): metric, unit, baseline, target, current value and a dated history.
- **`tools/goals.py`:** `check` (malformed file, duplicate or badly formed ids, missing targets, slices or epics naming an objective that doesn't exist; also run by `check_governance.py`), `show`, and `update O1.1 --value N`, which records the value and its date for a PR.
- **Work names its objective.** Epics and slices take `"objective": "O1"` in `slices.json`; tickets carry the label `goal:O1` from `tickets.py new --objective O1`, and sub-tickets inherit it. While an objective is active, a ticket that names none is refused.
- **The dashboard:** a **Goals** tab (each objective's progress, pace against its quarter, key results with start, now, target, progress and a trend line, owner, linked slices, epics and open tickets, and open tickets with no objective), and a goals panel on the Overview. Every text stays text; the trend line is drawn in the page, with no library.
- **The portfolio** shows each venture's goal and its active objectives' progress. The summary carries titles and numbers only, never the reasons or the history.
- **In existing repos:** `upgrade` adds an empty `founder/goals.json`; add it to the `decision` gate's `paths` in `founder/gates.json` yourself (that file is founder-owned).
- **Docs:** the handbook explains goals and key results, and the quarterly review sets them in `goals.json`.
- **Tests:** 15 new: progress up and down, roll-up to objectives, each malformed case, unknown objectives, updates with history, ticket labels and inheritance, and goal text staying text on the dashboard and in the summary.

## v1.8.0 (2026-11-23)

The dashboard follows the journey: this stage, and every document the team writes, grouped.

- **This stage** at the top of the Overview: phase and stage ("stage 2 of 30"), progress through the phase, what "done" means (the gate) and what's next; the blockers (blocked agents, founder items, approvals and decisions waiting); the agents working now with their tickets; and the latest documents.
- **Documents, grouped into Business, Product and Technical.** The tab (was "Business documents") opens with a tile per group: how many documents and the latest one. Each document is a card with its group, its feature (`specs/<feature>/`), its size and when it last changed, newest first; it opens in place.
- **Product and technical documents are picked up automatically:** `specs/*/spec.md` and `specs/*/ux/` (product), `docs/product/` (product), plans, research, data models, contracts, quickstarts and tasks under `specs/`, the rest of `docs/` and `.specify/memory/constitution.md` (technical). `founder/dashboard.json`'s `documents` still lists the business ones. At most 150 documents.
- **Docs:** the handbook describes both.
- **Tests:** 1 new: documents land in the right group with their feature, and the page has the stage panel and the grouped tab.

## v1.7.1 (2026-11-23)

- **Name the portfolio:** `name` in `founder/portfolio.json` (for example your holding company) is the portfolio page's title and heading; empty means "Portfolio". Change it any time; the next hourly build shows it. A venture's dashboard can show the same name on its link back, with `portfolio_name` in its `founder/dashboard.json`. Venture names still come from each venture's `founder/project.json`.
- In existing repos, add the two fields yourself (both files are founder-owned and behind the `deploy` gate).
- **Tests:** 1 new: the name is one line of at most 80 characters, defaults to "Portfolio", and stays text.

## v1.7.0 (2026-11-23)

The dashboard shows the AI team as agents.

- **Org chart** at the top of Team and board: you as CEO and chair, Claude as chief of staff, the six roles, and the advisory board (advice only, no vote) on the side, each with its status.
- **A card per AI agent:** avatar with a status dot, an "AI agent" badge, its plugin name (`solo-to-scale:<role>`), what it owns, the ticket it's working on (or blocked on), its heartbeat in words with the next run ("weekdays at 09:00 UTC, next in 18h"), what it last did, its stories done and its spend against budget.
- **Your AI team on the Overview:** every agent's avatar and status at a glance. Avatars also appear in Agent activity and the team table; advisors get an "AI advisor" badge.
- Built from data the page already had (heartbeats, tickets, the activity log, costs, team.json); still no server. The `board` budget in `founder/heartbeats.json` is not shown as an agent.
- **Tests:** 1 new: the page carries the org chart, the agent cards and the status words, and the board budget isn't an agent.

## v1.6.0 (2026-11-23)

The dashboard and the portfolio: sort, filter and act from the page, still with no server.

- **Sort any table:** click a column heading; click again to reverse. Money and ages sort as numbers, and empty values go last.
- **Filter the long tables:** a search box and filters where they help: stories (epic, slice, status), slices (status), epics, open tickets (role, state), decisions (status, register), approvals (gate), the cost log (role, measured or estimated); in the portfolio, approvals (venture, gate), decisions and founder items, merges and per-role costs. A filter only appears when it has two or more values.
- **Approve or Reject in one click:** next to each approval waiting, on the dashboard's Overview and Approvals inbox and the portfolio's Needs you. The button opens the request's comment box on GitHub and copies `/approve` or `/reject ` for you to paste; you still send it from your own account, so the gate is unchanged. Buttons appear only for `github.com` links.
- **Fix:** an approval with no date no longer reads "requested by …,  ago".
- **Docs:** the handbook describes sorting, filters and the approve buttons.
- **Tests:** 2 new: both pages carry the sortable, filterable table and the approve actions, limited to GitHub links, and never use HTML strings.

## v1.5.1 (2026-11-23)

- **Back to the portfolio from each dashboard:** set `portfolio_url` in a venture's `founder/dashboard.json` and its dashboard shows a "← Portfolio" link at the top. Only an `https://` address is used. New repos get the empty field; in existing repos, add it yourself (the file is founder-owned and behind the `deploy` gate). The portfolio already links each venture to its dashboard.
- **Tests:** 1 new: the link appears only for an `https://` address.

## v1.5.0 (2026-11-23)

Slice 5 of `ROADMAP.md`: the portfolio. The roadmap is complete.

- **One overview of several ventures,** each in its own repo, with four tabs: Overview (a card per venture: stage, slices, approvals waiting, decisions and founder items, tickets, spend against budget, and whether its data is current), Needs you (every approval waiting across the ventures, oldest first, linked to its repo), Activity (what each team did, and recent merges) and Costs (per venture and per role).
- **`founder/portfolio.json` (founder-owned, the `deploy` gate):** the other ventures and where the overview is served. No ventures means no portfolio. `upgrade` adds it to existing repos; add it to the `deploy` gate's paths yourself.
- **Summaries, never documents:** the `dashboard` workflow now also keeps a short summary (`build_dashboard.py build --summary`) as the `dashboard-data` artifact. `tools/build_portfolio.py build` reads the newest one from each venture with `PORTFOLIO_TOKEN` (read-only Actions access), never runs a venture's code, checks repo names before calling GitHub, caps the download size, lists a venture it can't read with the reason, and marks an old summary stale.
- **`portfolio` workflow:** every hour and on changes to `founder/portfolio.json`; deploys to Cloudflare Pages only behind a Cloudflare Access login, with the dashboard's `guard` and `verify`, now shared. On the page, every text is shown as text and links from a venture's summary may only point to GitHub.
- **The Claude page stays as the backup:** `publish-views` publishes the overview when a portfolio is set up.
- **Docs:** the handbook explains the portfolio and its 10-minute setup.
- **Tests:** 6 new: the summary carries no business documents; the overview reads the newest unexpired summary, drops duplicates and lists unreadable, not-upgraded and malformed ventures; bad, oversized and old summaries are flagged; `PORTFOLIO_TOKEN` is used when set; no ventures means no portfolio; hosting is behind a login.
- **Roadmap:** slices 4 and 5 are done.

## v1.4.0 (2026-11-23)

Slice 4 of `ROADMAP.md`: the startup dashboard.

- **One page, ten tabs:** Overview (what needs you, latest activity, recent merges), Business documents, Progress trace, Roadmap, Scope and journey, Team and board, Agent activity (what the roles did and said to each other), Decisions, Approvals inbox (only the founder's own `/approve` counts) and Costs (spend against budget per role, the 80% warning and the 100% stop).
- **`tools/build_dashboard.py build`:** builds the page from the repo, through the existing generators, and from GitHub: the activity log, open tickets, approval requests, the month's cost log and merged pull requests. If GitHub can't be reached, the repo tabs are still built and the page says what's missing. Every text is shown with `textContent` and the embedded data is escaped, so nothing an agent or an issue says can run in the browser. The page has a strict content security policy, `noindex` and a `robots.txt` that disallows everything.
- **`dashboard` workflow:** rebuilds the page on every merge to main and every hour, and deploys it to Cloudflare Pages at the host in `founder/dashboard.json`. Until hosting is set up it only builds.
- **Behind a login, fail closed:** `guard` allows a deploy only when a Cloudflare Access application with a login policy covers both the host and `<project>.pages.dev`. A path-only rule, a preview-only wildcard, an `everyone` policy, a `bypass` policy or an unreadable API all stop the deploy. After each deploy, `verify` fails the run if an anonymous visitor gets the dashboard.
- **`founder/dashboard.json` (founder-owned, the `deploy` gate):** the host, the Pages project and the documents to show. `upgrade` adds it to existing repos; add it to the `deploy` gate's paths yourself.
- **The Claude page stays as the backup:** `publish-views` publishes the same page, and `founder/artifacts.md` gets a row for it.
- **Docs:** the handbook explains the tabs and the 15-minute setup (Cloudflare domain, Pages project, Access application, two secrets).
- **Tests:** 14 new, against a fake GitHub and a fake Cloudflare API: hostile text stays text; only the founder's `/approve` counts in the inbox; costs and budgets match the cost log; a GitHub outage still builds; documents never leave the repo; eight ways of being unprotected each stop the deploy; an exposed page fails `verify`.
- **Roadmap:** slice 3 is done.

## v1.3.0 (2026-11-23)

Slice 3 of `ROADMAP.md`: heartbeats and budgets.

- **`founder/heartbeats.json` (founder-owned, the `budget` gate):** per role, whether its heartbeat is on, its schedule (cron, UTC) and its monthly AI budget in USD, plus the API prices used to cost a run. Heartbeats start off; a role without a budget never runs one. `init` writes the budgets from its answers; `upgrade` seeds them from `founder/team.md`'s budget table, which now points here as the only copy.
- **`tools/heartbeat.py`:**
  - `start <role>` refuses (exit 6) when the heartbeat is off, no budget is set, the budget is spent, or another run of the role is active (a `refs/heartbeats/<role>` lock, stale after 6 hours). Otherwise it resumes the role's own claimed ticket or claims one ready ticket with slice 2's atomic claim; with nothing ready it exits 2 and frees the lock.
  - `end <role>` records the run's AI usage cost in the month's `cost-log` issue: measured from the Claude Code session transcript, given with `--usd`, or the policy's flat estimate, marked as such. It frees the run lock and reminds the role about a ticket it still holds.
  - Budgets: a warning at 80% (cost log and ticket), a hard stop at 100%. At 100% `start` opens one `budget` approval request; the founder's own `/approve` adds one more month's budget for that month. Nothing else raises it.
  - `plan` prints each role's schedule, budget and spend, and the prompt for its cloud scheduled task; `costs` shows the month per role.
- **`heartbeat` skill** (the 14th): one unattended run, one ticket, within budget; finish with a pull request, a hand-off, a blocker or an approval request, then `end`. No questions to the founder inside a run.
- **Gates:** `founder/heartbeats.json` is a gated path of `budget` in new repos' `founder/gates.json` (existing repos: add it yourself).
- **Review and handoff:** the weekly review reports cost per role from the cost log; the handoff records an interactive session's cost too.
- **Tests:** 9 new, against a fake GitHub: off, unbudgeted and spent roles never claim; a second concurrent run stops; resume beats a new claim; costs are summed across pages and months; 80% and 100% fire once; only the founder's `/approve` adds budget; transcripts are costed once per message; `upgrade` reads budgets from the team table.
- **Roadmap:** slices 1 and 2 are done.

## v1.2.0 (2026-11-23)

Slice 2 of `ROADMAP.md`: agent coordination.

- **`tools/tickets.py`:** roles delegate through GitHub issues labelled `ticket` and `role:<role>`.
  - `new` opens a sub-ticket with its parent (also linked as a GitHub sub-issue) and its blockers; `queue` lists a role's ready tickets; `tree` shows a parent and its sub-tickets.
  - `claim` is atomic: it creates a `refs/claims/<n>` ref, and creating a ref that exists fails, so only one claimant wins. It refuses another role's ticket, a closed one or a blocked one, and anything unclear claims nothing.
  - `handoff` moves a ticket to another role and frees the claim; `block` and `unblock` edit the ticket's "Blocked by" line; `release` lets go.
  - `done` closes a ticket, frees the claim, unblocks every ticket that waited only on it, and tells the parent when its last sub-ticket closes.
  - Only the claim holder, or the ticket's role when nobody holds it, can release, hand off or finish it.
- **Activity log:** every action is a comment on the ticket and an entry in one issue labelled `activity-log`; `log` reads it, by role or ticket. Agents' text is quoted, so it never reads as a founder's `/approve`.
- **`coordinate` skill** (the 13th): how roles claim, delegate, hand off, block and finish. Hand-offs name `role:<name>`, never `@<name>`, which would notify a real GitHub user.
- **`tickets` workflow:** when an issue closes any other way (a merged pull request, the founder), it frees the claim and unblocks what waited on it.
- **`claim`:** story-group claims take the same atomic lock.
- **Review and handoff:** the weekly review summarises team activity; the handoff closes out the claimed ticket.
- **Tests:** 10 new, against a fake GitHub: a second claimant always loses, even before the label is added; GitHub errors claim nothing; hand-offs, blockers, `done` and the workflow path wake the right tickets.

## v1.1.0 (2026-11-23)

Slice 1 of `ROADMAP.md`: founder approval gates.

- **`founder/gates.json` (founder-owned):** the critical actions only the founder approves: hire, budget, deploy, external, spend, decision, pricing, legal (`ask`), and secrets (`off`, founder only). Each gate can list file `paths`.
- **`tools/approval.py`:** `request` opens an approval issue (`needs-founder`, `gate:<name>`); `check` answers approved, waiting or no; plus `status`, `inbox` and `pr`. Only the founder's own `/approve`, `/approve always`, `/reject` or `/revoke` comment counts, and the latest wins. Everything unclear fails closed.
- **`gate` skill:** agents check before any gated action, request approval, stop that action and carry on with other work.
- **`founder-gates` workflow:** a pull request that changes a gated file passes only after a founder adds the `founder-approved` label.
- **Review and handoff:** the weekly review lists approvals waiting; handoffs list the requests a session opened.
- **Docs:** `ROADMAP.md` with the five slices toward an always-on AI team; the handbook explains the gates.
- **Tests:** 9 new, against a fake GitHub: non-founder comments, bots and labels never approve; one gate never covers another; standing rules respect scope and `/revoke`; GitHub errors and a missing policy fail closed.

## v1.0.2 (2026-11-23)

- Fix: the governance check no longer fails on register tables that have no status column, such as an approvals log of D- rows. Their IDs are still read, so citing them stays valid. A row in a table that has a status column still fails when its status is empty. Before, `upgrade` to 1.0.1 replaced a repo's own check and then reported every log row as "has no status".
- Tests: an empty status still fails, and a log table without a status column passes.

## v1.0.1 (2026-11-20)

- Fix: `init` and `upgrade` now enable the plugin in an existing `.claude/settings.json`. Before, `upgrade` left that file alone as founder-owned, and `init` only proposed the change. A repo whose own copies of `handoff`, `record-decision` and `weekly-review` were replaced then had none of those skills in cloud sessions or scheduled tasks. Only the plugin's marketplace and enabled flag are added; every other key is kept, and the rest stays a proposal.
- Tests: the legacy fixture now has a settings file with hooks and no plugin, the case that exposed the bug.

## v1.0.0 (2026-11-20)

- **Skills (11):** `init`, `upgrade`, `handoff`, `board-review`, `record-decision`, `weekly-review`, `release-check`, `publish-views`, `claim`, `product-design`, `design-system`. Each is under 80 lines and starts with the read-narrowly rule; details sit in `references/`.
- **Roles:** 7 team roles, 4 board advisors (growth, owner, customer and risk lenses) and an optional sales advisor, each with one source in `roles/*.yaml`. `scripts/sync_agents.py` generates the Claude Code and Codex agents from them; model tiers come from `models.yaml`.
- **Hooks**, shared by both tools:
  - context guard: Claude Code limits on percentage and tokens; Codex hands off at compaction
  - session start
  - stop check with loop guards
  - Claude status line
  - Codex `PreCompact` and `PostCompact`
- **Templates:**
  - Founder HQ
  - `AGENTS.md` and `CLAUDE.md`
  - the engineering standards
  - the Claude Project pack
  - generalised repo tools (governance check, roadmap, team and traceability data, claim, test-area), with tests
  - the governance workflow and an optional cross-review job
  - the story-group issue template
- **`init` and `upgrade` engines:**
  - never overwrite a file; existing files get merge proposals instead
  - plugin-owned, sectioned and founder-owned files are kept apart
  - legacy-repo mapping, and rename reports
- **Team view:** the four board seats beside the founder; one leftover domain term removed.
- **Handbook:** both diagrams redrawn as Mermaid; the "anything else hard to reverse" routing row added. CI fails if the handbook disagrees with `models.yaml` or `governance.json`.
- **One copy of the protocol:** it moved to `templates/founder/operating-protocol.md`, and the bootstrap prompt now points to it.
- **CI:**
  - tests on Linux, macOS and Windows
  - manifest check against both tools' documented fields
  - generated-file drift
  - skill and role sizes
  - project-name denylist

## v0.1.0 (2026-11-20)

- Repository skeleton: Claude Code and Codex marketplaces, both plugin manifests, install guide, `BUILD.md` and `sources/`.
- No project names: `init` asks for the name and stores it in `founder/project.json`; CI checks the repo against the `PROJECT_NAME_DENYLIST` secret.
- `templates/views/team-view.html`: the team-view page, with the project name as a placeholder.
- `docs/handbook.md`: the operating-system handbook, the single source for its Claude Docs view.
