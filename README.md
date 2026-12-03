# kickoff

**Turn a human team, an idea and a deadline into a repo where everyone is coding in parallel within the hour. Each person works on what they're best at, with no merge conflicts.**

A Claude Code skill for hackathons and other fast-paced team projects. Run it once at the start. It interviews your team, locks the system design, assigns work by each member's strengths, and scaffolds the repo so people don't step on each other.

> This is for teams of **people** using Claude Code together, not for spawning AI agent swarms.

<!-- TODO: add a 60-second demo GIF here -->

## What it does

1. **Interviews you** in short multiple-choice batches covering the product, deadline, stack, and your team (paste a list like `Maria: React, Figma / Nikos: Python, ML`).
2. **Locks the contracts** by writing the architecture doc, API spec or shared types, DB schema, and mocks, so nobody waits on anybody.
3. **Assigns work by strength.** It fills the critical path first, names an integrator, balances the load, and writes a cut list in case you fall behind.
4. **Scaffolds a conflict-free repo.** Every folder has one owner, dependencies are installed upfront, a formatter runs on commit, a pre-push build check runs, and a `CLAUDE.md` keeps each teammate's Claude Code in its lane.
5. **Hands out briefs.** Each member gets `docs/team/<handle>.md` with their tasks, owned paths, and a ready-to-paste starter prompt.

Run it again later for **status**, **rebalance**, **contract change**, or **pre-demo** checks.

## Install

**As a Claude Code plugin**
```
/plugin marketplace add YOUR_GITHUB_USER/kickoff-plugin
/plugin install kickoff@kickoff-plugin
```

**As a standalone skill**
```bash
git clone https://github.com/YOUR_GITHUB_USER/kickoff-plugin /tmp/kickoff-plugin
mkdir -p ~/.claude/skills/kickoff
cp /tmp/kickoff-plugin/skills/kickoff/SKILL.md ~/.claude/skills/kickoff/
```

**For your whole team**: copy `skills/kickoff/` into your project's `.claude/skills/` folder and commit it.

## Usage

In Claude Code, inside your (empty or existing) project folder:
```
/kickoff We're 4 people, 24h, building a study-buddy app. Team: ...
```
If you installed it as a plugin, the command may appear as `/kickoff:kickoff`. Type `/kick` and pick it from the menu.

## Example

A 4-person team at a 24-hour hackathon. Lines starting with `>` are typed by the user.

### 1. Start it in an empty folder

```
~/hackathon/studybuddy $ claude

> /kickoff 24h hackathon, ends tomorrow 15:00. Idea: an app where students upload
  lecture PDFs and get auto-generated quizzes + a study plan. Team:
  Alex (Python, FastAPI, some DevOps, senior)
  Priya (React, Tailwind, Figma)
  Sam (Python, ML, LLM APIs, wants to try frontend)
  Jordan (product, pitching, some JS, beginner)
```

Kickoff checks the folder first (empty, no git repo, `gh` signed in), then asks only what's still missing, as multiple choice:

```
Demo moment   ● Upload PDF → quiz appears → answer → study plan updates (Recommended)
Deploy        ● Vercel (web) + Render (API) (Recommended)
Git workflow  ● Direct-to-main (Recommended for 4 people)
Issues        ● Create GitHub issues + milestone (Recommended)
```

### 2. Architecture and contracts (the only approval step)

```
  [React app] ──► [FastAPI] ──► [Postgres]
                      │
                      └──► [Quiz service: PDF → text → LLM → quiz JSON]

Real for demo:   upload,

## Why no merge conflicts?

- **Contracts first:** shared interfaces are frozen and mocked before anyone splits off.
- **Single ownership:** every path has exactly one owner, so people add files and don't edit each other's.
- **Hot files settled upfront:** lockfiles, route registries, and env files are set up once, with extension points.
- **Direct-to-main by default**, with rebase-on-pull and a pre-push build check. Branches and PRs are optional.
```

## Contributing

Issues and PRs welcome, especially reports from real hackathons about what worked and what didn't.

## License

MIT
