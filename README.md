<p align="center">
  <img src="assets/logo.png" alt="Tití Logo" width="350">
</p>

<p align="center">
  <strong>🇺🇸 English</strong> | <a href="README.es.md">🇪🇸 Español</a>
</p>

# 🐒 Tití — Prompting is all you need

> **Stop vibe coding, flow with Tití.**
> *Deja el vibe coding, fluye con Tití.*

A structured prompting methodology for development teams using
[Claude Code](https://code.claude.com), implemented as a family of skills.
Born in Colombia 🇨🇴, named after the cotton-top tamarin (*tití
cabeciblanco*): small, agile, and precise.

---

> ## 🚧 Work in progress
>
> This is an **early version (v0.x)** of the methodology and its skills.
> It is in the design, testing, and calibration phase with real-world
> cases, and **may change without notice** until it is made official as
> v1.0. Feedback, issues, and usage reports are welcome starting now.

---

## The problem

Engineers vibe-code: they tell Claude *"this doesn't work, fix it"* — no
context, no analysis, no structure — and iterate endlessly on the same
problem without ever questioning it. The result is familiar: never-ending
sessions, context polluted with failed attempts, patches that suppress
symptoms, and zero learning for the team.

The problem is not the model. It's how you talk to it.

Just as *Attention Is All You Need* changed the architecture of the models,
Tití aims to change the architecture of how developers communicate with
them.

## The methodology

Tití structures every interaction with Claude in two phases, governed by
**10 commandments**. Commandments 1–5 are the engineer's responsibility
(diagnosis); 6–10 are the model's (disciplined execution).

### Phase 1 — Diagnosis

The engineer provides the knowledge the model cannot infer.
No complete diagnosis, no code gets touched.

| # | Commandment | Core idea |
|---|-------------|-----------|
| 1 | **Describe the symptom, literally** | The exact error, the stack trace, the screenshot. Never from memory. |
| 2 | **State the reproduction condition** | What action triggers it, with what data, in what environment. |
| 3 | **Define the expected behavior** | What correct looks like, in observable terms. |
| 4 | **Point to the sources of truth** | Files, docs, and codebase patterns to validate against. |
| 5 | **Formulate the gap hypothesis** | Where you think the gap is and why. Tití's signature: think before delegating. |

### Phase 2 — Execution

| # | Commandment | Core idea |
|---|-------------|-----------|
| 6 | **Turn the expected behavior into an executable check** | A test that fails reproducing the bug, before the fix. |
| 7 | **Attack the root cause, don't suppress the symptom** | No empty catches, no retries that hide, no commented-out tests. |
| 8 | **Demand evidence, not claims** | Check output, command, and result. Never "done, fixed". |
| 9 | **Two failed corrections = polluted context** | `/clear` and restart with a structured handoff, not stubborn iteration. |
| 10 | **If you can't verify it, don't ship it** | No green check, no commit; no evidence, no merge. |

The methodology is **recursive**: when a session gets polluted, Tití
generates a copy-paste-ready handoff prompt that has exactly the structure
of commandments 1–5. The output of a failed Tití is a Tití prompt.

## Skills

| Skill | Status | What it does |
|-------|--------|--------------|
| [`titi-hotfix`](skills/titi-hotfix/SKILL.md) | 🚧 v0 | Turns any bug report into a diagnosed hotfix, with a verified root cause and evidence. |
| `titi-feature` | 🗺️ Roadmap | Structure the construction of a new feature. |
| `titi-refactor` | 🗺️ Roadmap | Refactor with explicit context and scope. |

### Installing `titi-hotfix`

Copy the skill folder into your project:

```bash
mkdir -p .claude/skills
cp -r skills/titi-hotfix .claude/skills/
```

Or install it globally for all your projects:

```bash
cp -r skills/titi-hotfix ~/.claude/skills/
```

### Usage

Invoke it explicitly:

```
/titi-hotfix login fails after session timeout
```

Or let it trigger on its own: when you report a bug vaguely ("this doesn't
work"), Tití will stop you and demand the full diagnosis before touching
any code. That initial friction is the methodology working.

When a fix closes successfully, Tití leaves an auditable report in
`titi_output/fixes_applied/` — your team's logbook of confirmed and
refuted hypotheses.

## Tití and macro methodologies (BMAD, Spec-kit, BMALPH...)

Tití doesn't compete with process frameworks like BMAD, Spec-kit, or
BMALPH — it operates at a different layer:

```
Macro methodology → what to build and in what order       (process level)
Tití              → how to communicate each task to Claude (conversation level)
Vibe coding       → no layer at all, pure chaos
```

**If you already have a macro methodology**, Tití moves in as a
**tenant**: it settles into your process without demanding changes to the
building. BMAD, Spec-kit, or BMALPH give you the macro structure — phases,
specs, stories — but when the engineer sits down to execute a concrete
task, they are alone in front of Claude. That's where *"it doesn't work,
fix it"* shows up. Tití inhabits exactly that gap: the individual
conversation inside each story or spec your methodology already defined.

**If your project was born without a methodology** — like so many — Tití
works just as well on its own: it needs no prior specs, epics, or phases
to operate. It is the cheapest entry point into disciplined work: you
start by structuring each conversation, and if you ever adopt a macro
framework, Tití is already there, ready to move in as a tenant.

## Backed by

The execution commandments (6–10) are aligned with Anthropic's official
guidance; the diagnosis commandments (1–5) come from empirical practice in
real projects and converge with that guidance — with one original
contribution: the **gap hypothesis** (commandment 5), which demands an act
of reasoning from the engineer before delegating.

Official references:

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Anthropic engineering blog
- [Anthropic Academy](https://anthropic.skilljar.com/) — official courses (Claude Code 101, Agent Skills, Subagents)

## Project status and contributions

- **v0.x — work in progress.** The commandment structure, report formats,
  and handoff protocol are being calibrated against real bugs.
- v1.0 will be made official once the `titi-hotfix` skill has been tested
  on enough cases and the methodology is frozen.
- Ideas, use cases, results? Open an [issue](../../issues) — reports of
  "I used Tití on this bug and here's what happened" are especially
  valuable.

## License

[MIT](LICENSE) — use, modify, and share freely, keeping the attribution.

---

*Tití — Prompting is all you need. The first structured prompting
methodology for Claude Code born in Latin America.* 🇨🇴
