---
name: kickoff
description: Kick off a hackathon or fast-paced team project: interview the team, lock the system design and contracts, assign work by each member's strengths, and scaffold a conflict-free repo.
---

# Hackathon Kickoff

Turn a team, an idea and a deadline into a repo where every member is coding in parallel within the hour, on work that fits their strengths, without stepping on each other.

**Core principle: conflicts are prevented by design, not resolved at merge time.** Three mechanisms do this:
1. **Contracts first.** Shared interfaces (API spec, types, DB schema, events) are written as code and frozen before parallel work starts. Mocks let people build against them right away.
2. **Single ownership.** Every path in the repo has exactly one owner. People add files in their own area. They don't edit someone else's.
3. **Hot files settled upfront.** Lockfiles, router registries, env files, schema and config are created once during kickoff, with extension points so features rarely need to touch them. When they must change, only the integrator changes them, or it is announced first.

Time is the scarcest resource. Ask only what changes the plan, offer recommended defaults, and decide the rest yourself, listing those decisions as assumptions.

---

## Phase 0: Read the room (no questions yet)

Before asking anything, check what already exists: whether this is a git repo, existing code, README, package manifests, git remote, `gh auth status`, and any brief or doc the user passed as an argument. Never ask for something you can find out yourself.

## Phase 1: Intake interview

Use AskUserQuestion in batches of up to 4 questions. Skip anything already answered. Prefer multiple choice with a **(Recommended)** option. Free text is always allowed.

**Batch A: Product**
- One-line pitch, plus the **demo moment** (what judges or users see in the 3-minute demo)
- Must-haves vs nice-to-haves
- Judging criteria, sponsor prizes, required APIs or tech

**Batch B: Constraints**
- Time left until code freeze and until the demo
- Deployment target (Vercel, Render, Fly, local-only demo, mobile build, ...)
- Stack, if decided. If not, propose one from the team's strengths (see Defaults).
- Existing assets: API keys, datasets, designs, prior code

**Batch C: The team** (this matters most)
For each member: name, GitHub handle, primary and secondary strengths (frontend, backend, ML/data, infra/DevOps, mobile, design/UX, product/pitch), experience level, what they want to learn or avoid, and availability (leaving early, joining late).
Accept a pasted free-text list such as `Maria: React, Figma, senior / Nikos: Python, ML, wants to try Rust`. Parse it into a table and confirm it in one question.

**Batch D: Working agreements**
- Git host, and whether to create issues or a board (default: yes if `gh` is authenticated and the team has 3 or more people, otherwise no)
- Git workflow: **direct-to-main** (recommended for up to ~5 people working in separate folders), or branches + small PRs (larger teams, many beginners, or projects that live on after the demo)
- Is everyone using Claude Code? If so, generate per-member starter prompts.

Stop interviewing as soon as you can draw the architecture.

## Phase 2: System design and contracts

Write `docs/ARCHITECTURE.md` with:
- A component diagram (mermaid) and the data flow of the **demo path**
- The stack with pinned major versions
- Data models, the API surface, third-party services
- What is **real vs mocked** for the demo

Then write the contracts **as code**, not prose:
- An OpenAPI spec, or a shared types module (`packages/shared/types.ts`, pydantic models, protobuf, ...)
- DB schema, initial migration and seed data
- Event and message names, if any
- A mock server or fixtures, so frontend and ML work never waits on backend

**Gate:** show a short summary (diagram, contract list, real vs mocked) and get an explicit OK. This is the only mandatory approval. Afterwards, contract changes go through the integrator (see Phase 3).

## Phase 3: Work breakdown and assignment

Split the work into workstreams that map to **directories**. Use vertical slices (feature-owned, full stack) when members are generalists, and horizontal layers when they are specialists.

Each task has: `id`, title, owner, **owned paths**, depends-on, contract provided or consumed, size (S ≤ 1h, M ≤ 3h, split anything larger), and a definition of done.

Assignment rules:
- Fill the **critical path first**, using each member's primary strength.
- Make the strongest generalist the **integrator**. They own contracts, shared and hot files, dependency additions, keeping main green, and deployment. Give them a lighter feature load.
- Put "want to learn" requests and less experienced members on work that is off the critical path but visible in the demo, ideally next to their strengths.
- Give someone the **pitch, demo script and deploy** from the start, never "whoever is free at the end".
- Balance the load: nobody gets more than about 1.3x the average estimated hours. Account for availability.
- Write a **cut list**: what to drop, in order, if the team falls behind.

Set milestones relative to the deadline:
- **T+1h**: everyone runs the scaffold locally
- **~25%**: walking skeleton (UI to API to DB, end to end, ugly but real)
- **~60%**: demo path works on main
- **~80%**: feature freeze, deploy works
- **rest**: polish, seed demo data, record a fallback video, rehearse

Show the assignment table and let the team confirm or swap before you write any files.

## Phase 4: Scaffold the repo (one commit on main, before anyone starts coding)

- **Directory layout mirrors ownership**, e.g. `apps/web/features/<feature>/`, `services/api/routes/<feature>.py`, `ml/`, `infra/`.
- **Install every dependency you can foresee now.** Lockfile conflicts are the top merge pain at hackathons. Later dependencies go through the integrator, or are announced in team chat before anyone touches the lockfile.
- **Extension points instead of shared edits**: one file per route with auto-registration, one migration file per change, folder-per-feature components, a complete `.env.example` with every key.
- **Formatting kills whitespace conflicts**: formatter and linter config, a pre-commit hook that formats on commit, `.editorconfig`, `.gitattributes` (line endings).
- **Git workflow** (per Batch D):
  - *Direct-to-main (default):* no branches or PRs. Add a **pre-push hook** that runs build/typecheck in under 30 seconds, and have everyone run `git config pull.rebase true` and `git config rebase.autoStash true`. Rules: pull every 30–60 minutes, push small commits often, whoever breaks main fixes or reverts it immediately, and contract or hot-file changes get a heads-up in team chat before pushing.
  - *Branches + PRs:* `CODEOWNERS` generated from the ownership map, a PR template, branch naming `<handle>/<task-id>-<slug>`, PRs under ~300 lines.
- **Minimal CI** (under 3 minutes): install, lint, typecheck or build, tests. With direct-to-main it runs after the push, so it alerts rather than blocks. The pre-push hook is the real gate.
- `README.md`: run in 3 commands or fewer, including a **mock mode**.
- Root `CLAUDE.md` with the project summary, stack, commands, conventions, the chosen git workflow and the ownership map, plus these rules:
  - "Only edit paths owned by your current task. For anything else, add a request to `docs/requests.md` or ask the owner."
  - "Contracts (`packages/shared`, `openapi.yaml`, `db/schema`) are read-only except for the integrator."
  - "Small commits, pull (with rebase) often. Never push a red build."
- **Walking-skeleton stub**: the frontend calls a backend `/health` and renders the result, plus a deploy pipeline stub if the target allows it.

Verify that install, build, run and tests all pass. Commit. Push only after the user confirms.

## Phase 5: Briefs and tracking

For each member, write `docs/team/<handle>.md` containing:
- Their mission in one line
- Tasks in order, each with a definition of done
- Owned paths
- Contracts they consume and provide (linked), and which mock to use until the real dependency lands
- Who to ping for what
- A **starter prompt** for their own Claude Code session, e.g.:
  `Read CLAUDE.md and docs/team/<handle>.md. Start task T3. Stay inside your owned paths. Pull before you start and push small commits.`
  If the team chose branches + PRs, add: `Work on branch <handle>/T3-<slug> and open a PR when done.`

Write `docs/PLAN.md` with the assignment table, timeline, critical path, cut list, sync times (a short stand-up at each milestone) and the assumptions made.

If `gh` is available and the team agreed to issues, create labels, a milestone and one issue per task with its assignee. **Ask before creating anything on the remote.**

## Phase 6: Wrap up

Print:
1. The assignment table
2. Each person's **first task** and starter prompt
3. Milestone times in local time
4. Assumptions and open risks

---

## Re-run modes

If `docs/PLAN.md` already exists when invoked, ask which mode to run:
- **status**: read commits on main (plus branches and PRs, if used) and issues, compare them with the plan, flag critical-path slips, propose cuts or swaps.
- **rebalance**: someone is blocked, left or finished early. Reassign while keeping single ownership, then update PLAN, the briefs and the ownership map (and CODEOWNERS, if used).
- **contract change**: update the contract, regenerate types and mocks, list affected owners and tasks, and notify them in `docs/requests.md`.
- **pre-demo**: run the freeze checklist. Main deploys cleanly, demo data is seeded, secrets are not committed, a fallback recording exists, the demo script has been rehearsed, and the cut list has been applied.

## Defaults (use when the team doesn't decide)

- Choose **boring tech the team already knows** over anything new. An unfamiliar stack costs more than it gives back in a day.
- Web app, mixed team: React or Next.js + TypeScript; a backend in the team's strongest language (FastAPI or Node); Postgres via a hosted provider, or SQLite; deploy to Vercel or Render.
- ML-heavy: keep the model behind one HTTP endpoint with a canned-response mock from minute one.
- Fewer than 3 people: skip CI and issues, but keep contracts, ownership, the pre-commit formatter and the pre-push hook.
