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
 
## What is "a Tití"?
 
In this methodology, **a Tití is a project with one particular purpose** —
a microservice, a monolith, a POC, a backend+front. The boundary of a Tití
is a boundary of **comprehension, not deployment**: one repo can contain
several Titís, and a huge service is usually several Titís living in the
same deployable.
 
Everything in the methodology is **hypothesis-driven engineering**: every
interaction starts by declaring a hypothesis (where the bug is, how the
system is structured) and ends with a verdict (confirmed or refuted). You
don't have to be right — you have to think before delegating.
 
## The lifecycle
 
```
/titi:design     →  design the Tití       (what it is, its domains, its boundaries)
/titi:prototype  →  prototype its frontend (brief → concepts → working MVP)
/titi:feature    →  build on top of it    (roadmap)
/titi:hotfix     →  repair with evidence  (v0)
```
 
## Skills
 
| Skill | Status | What it does |
|---|---|---|
| [`/titi:design`](skills/design/SKILL.md) | 🚧 v0 | Designs your Tití at a very high level — domains, boundaries, relationships — expressed as navigable visual maps. Nothing is read without your consent; nothing is generated without your confirmation. |
| [`/titi:prototype`](skills/prototype/SKILL.md) | 🚧 v0 | Takes a brief to a working frontend prototype: design concepts with their own identity, a validated pilot screen, then the rest. You approve by seeing, never by reading tokens. |
| [`/titi:hotfix`](skills/hotfix/SKILL.md) | 🚧 v0 | Turns any bug report into a diagnosed hotfix, with a verified root cause, evidence, and a traceable commit. |
| `/titi:feature` | 🗺️ Roadmap | Structure the construction of a new feature, gated by the design map. |
| `/titi:poc` | 🗺️ Roadmap | Validate one idea fast: one hypothesis, one feature, an opinionated stack. |
| `/titi:refactor` | 🗺️ Roadmap | Refactor with explicit context and scope. |
 
### Installation
 
Add the marketplace and install the plugin:
 
```
/plugin marketplace add gaduranb/prompting-is-all-you-need
/plugin install titi@titi
```
 
## `/titi:design` — the design layer
 
Before building anything, design your Tití: a **structural hypothesis** of
its domains, what stays outside its boundary, and how its parts relate —
at very high level (no contracts, no endpoints, no ports; that comes
later, elsewhere).
 
The design is expressed as **maps** that live in `titi_output/titi_map/`:
 
```
titi_output/titi_map/
  titi-map.md                    ← level 0: the domains   (source of truth)
  titi-map.html                  ← its visual projection  (interactive, one file)
  titi-child-<domain>.md/.html   ← level 1: one domain expanded into features
```
 
How the map system works:
 
- **The markdown is the source of truth; the HTML is a projection** —
  interactive, branded, self-contained, navigable (click a domain → open
  its feature map; breadcrumb back; sibling navbar).
- **Data-driven layout:** the skill writes only the graph data
  (`const graph = {meta, nodes, edges}`) — an embedded JS engine
  computes all geometry at render time: barycenter rail ordering
  (Sugiyama), computed rail-side selection, perimeter ports with angular
  separation, node clearance, and label collision resolution. No
  hardcoded coordinates, ever.
- **Cross-domain references:** a `ref` node type represents a feature
  from another domain in the same Tití, drawn in the bottom rail with
  that domain's accent color + a "@ domain" chip.
- **Every map fits one screen.** Max ~9 nodes per map. If your system
  needs more, the map doesn't get bigger — the Tití gets split. A map
  that doesn't fit in human comprehension IS the diagnosis.
- **Deliberate laziness:** only level 0 is created up front. Each
  domain's feature map is generated the first time someone works there
  ("map pending" until then).
- Every node declares its purpose **and what is NOT its responsibility**
  — the line that keeps teams from mixing domains.
- Uncertainties are first-class: they go to **open hypotheses**, to be
  refuted by building — never into the graph as facts.
 
<p align="center">
  <img src="assets/titi-map-example.png" alt="Example: Tití map for a logistics platform" width="800">
  <br><em>Example: level 0 map of a logistics platform — 9 domains, 5 actors, 6 externals, all computed by the layout engine.</em>
</p>
 
## `/titi:prototype` — the prototyping layer

Takes a brief to a **working frontend prototype**, gated at every phase:

```
brief → design concepts → pilot screen → all screens
         (Gate 1)         (Gates 2a/2b)   (light gate per batch)
```

Nothing scales before it is validated: no screen is designed before Gate 1,
no pilot code before Gate 2a, no additional screens before Gate 2b. And you
**approve by seeing** — every gate presents a rendered design, never hex
codes or font names in the console. Gates and menus always use tappable
options, never plain text.

Invoking it bare opens a menu: **Full MVP** (the whole pipeline),
**Design System** (concepts only — delivers the package and stops),
**Continue project** (reads the project state and resumes at the right
phase), and **Brand assets** (coming soon). The menu is elastic: if your
message already carries intent and brief, it starts straight away.

### Concept-first: every project is born aesthetically from zero

There is no catalog of predefined aesthetic directions to pick from — that
is exactly what makes every AI-built product look like the same product.
Instead, Gate 1 derives 2–3 **concepts with their own identity** (a proper
name, a story, a palette) from the **material world of the subject**: the
real objects, materials, and lights of the brief's domain. A coffee shop
gets the crema of the extraction, the jute sack, the scale, the steam — not
a theme called *editorial-warm*.

The concepts must differ in surface technique *and* in temperature, so your
choice is a real choice. And there is an anti-flat floor: every surface
combines at least two of {border, layered shadow, blur, gradient, texture},
and every concept sheet opens with a hero strip that proves the concept at
full intensity.

<p align="center">
  <img src="assets/titi-prototype-concepts.png" alt="Example: Gate 1 for a Colombian coffee shop — three concepts, three worlds" width="800">
  <br><em>Gate 1 for a coffee shop: three concepts, three worlds — each derived from a real object of Colombian coffee, each with its own palette, technique, and signature.</em>
</p>

### What it orchestrates

Three layers, one criterion: design happens on the **Efecto** canvas (live
artboards, shaders, brand systems — you can edit them yourself),
implementation happens with **HeroUI v3** (queried through its real doc
scripts, because the model's memory of the library is considered outdated
by default), and the aesthetic judgment comes from **frontend-design**.
If the Efecto MCP isn't available, the whole flow still runs — the canvas
becomes self-contained HTML sheets and no gate changes.

### The deliverable is a contract, and it is the memory

Gate 1 materializes `titi_output/design_system/`:

```
titi_output/design_system/
  titi-tokens.md        ← the contract: concept, tokens, signature, gates passed
  design-preview.html   ← the approved concept sheet (self-contained)
  theme.css             ← tokens as CSS variables, ready for HeroUI
  assets/               ← exports of the approved artboard
```

`titi-tokens.md` is what makes the skill survive a closed session: it is
the single source of truth for design decisions *and* project state, so
**Continue project** resumes at the right phase without re-running gates
you already passed. Design and code never diverge because both answer to
that folder.

## `/titi:hotfix` — the repair layer
 
Structures every bug conversation in two phases governed by
**10 commandments**: 1–5 are the engineer's diagnosis (literal symptom,
reproduction condition, expected behavior, sources of truth, and the
**gap hypothesis** — Tití's signature), 6–10 are the model's disciplined
execution (failing test first, root cause, evidence, context hygiene,
no verification → no ship). Full detail in the
[skill](skills/hotfix/SKILL.md).
 
Every successful fix leaves:
 
- an auditable report in `titi_output/fixes_applied/` — your team's
  logbook of confirmed and refuted hypotheses, and
- a **traceable commit** (offered, never forced) with git trailers:
```
fix(auth): redirect expired sessions to /login
 
Resolved-by: Tití <titi-hotfix v0.1.0>
Titi-Hypothesis: refuted
Titi-Report: titi_output/fixes_applied/2026-07-11-session-timeout.md
```
 
Which makes your history queryable with plain git:
 
```bash
# How many fixes did Tití resolve this quarter?
git log --since="3 months ago" --grep="Resolved-by: Tití" --oneline | wc -l
```
 
The methodology is **recursive**: when a session gets polluted, Tití
prints a copy-paste-ready handoff prompt with exactly the structure of
commandments 1–5. The output of a failed Tití is a Tití prompt.
 
## Tití artifacts are versioned. Always.
 
Everything Tití produces lives in `titi_output/` and **travels with the
repo**: the maps are shared structural knowledge, the fix reports are the
team's audit trail. None of it is disposable build output — it is project
memory. Putting `titi_output/` in `.gitignore` is a deviation from the
methodology, and the skills will flag it.
 
## Tití and macro methodologies (BMAD, Spec-kit, BMALPH...)
 
Tití doesn't compete with process frameworks — it operates at a different
layer:
 
```
Macro methodology → what to build and in what order       (process level)
Tití              → how to communicate each task to Claude (conversation level)
Vibe coding       → no layer at all, pure chaos
```
 
**If you already have a macro methodology**, Tití moves in as a
**tenant**: it settles into your process without demanding changes to the
building. Macro frameworks give you phases, specs, and stories — but when
the engineer sits down to execute a concrete task, they are alone in front
of Claude. Tití inhabits exactly that gap.
 
**If your project was born without a methodology** — like so many — Tití
works just as well on its own. It is the cheapest entry point into
disciplined work, and if you ever adopt a macro framework, Tití is already
there, ready to move in as a tenant.
 
**Artifact philosophy:** macro methodologies own the project documents
(PRDs, constitutions, specs); Tití *consumes* them as sources of truth
and produces only conversation-sized artifacts — the design map, the
diagnosis, the fix report. Proportional specs: never a sledgehammer to
crack a nut.
 
## Backed by
 
The execution commandments (6–10) are aligned with Anthropic's official
guidance; the diagnosis commandments (1–5) come from empirical practice in
real projects and converge with that guidance — with one original
contribution: the **gap hypothesis**, which demands an act of reasoning
from the engineer before delegating.
 
The industry context makes the case: AI adoption is at record highs while
trust in AI output keeps falling, and the #1 reported frustration is code
that is *"almost right, but not quite"*. What teams say they need is
evidence and verifiability — exactly the layer Tití packages into every
conversation.
 
Official references:
 
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Anthropic engineering blog
- [Anthropic Academy](https://anthropic.skilljar.com/) — official courses (Claude Code 101, Agent Skills, Subagents)
## Project status and contributions
 
- **v0.x — work in progress.** The skills are being calibrated against
  real bugs, real systems (including a 116-feature production service), and
  real prototypes.
- v1.0 will be made official once the skills have been tested on enough
  cases and the methodology is frozen.
- Ideas, use cases, results? Open an [issue](../../issues) — reports of
  "I used Tití on this and here's what happened" are especially valuable.
## License
 
[MIT](LICENSE) — use, modify, and share freely, keeping the attribution.
 
---
 
*Tití — Prompting is all you need. The first structured prompting
methodology for Claude Code born in Latin America.* 🇨🇴