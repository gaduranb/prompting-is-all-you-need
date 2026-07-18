---
name: design
description: Tití methodology for designing a project (a "Tití") at a very high level. Produces the conceptual design of the system — its domains, boundaries, and relationships — expressed as navigable maps that serve as a visual guide, both for the other Tití skills and for other methodologies. Use this skill EVERY TIME the user wants to design or start a new project, understand or document the structure of an existing one, define domains or modules, know "what their system looks like" or "will look like", group features, or when they mention that their team confuses boundaries between modules/microservices. Also use it when another Tití skill needs the design as a source of truth and it doesn't exist yet.
---

# Tití Design

> Part of **Tití — Prompting is all you need**. A Tití is a project with a
> particular purpose. This skill produces its **high-level design**: the
> structural hypothesis of what composes it, what stays outside, and how
> its parts relate — BEFORE designing any part in depth. The design is
> physically expressed as navigable **maps**: that is its form, not its
> concept. It serves as a visual guide for the team, for the other Tití
> skills, and for any macro methodology coexisting with it.

---

## What this artifact is (and what it is NOT)

The Tití design is a **very high-level** artifact. It defines what the
Tití looks like or will look like: its domains, its boundaries, which
services belong to it and which stay outside. Nothing more. It can guide
both the other Tití skills and macro methodologies coexisting with it.

**The map NEVER contains:** API contracts, endpoints, variable names,
ports, database schemas, library decisions, or implementation details of
any kind. If the user drops to that level of detail during modeling,
record it as a note for the corresponding domain's design phase and
**bring the conversation back to map altitude**. The map's question is
"what parts does it have and how do they talk?", never "how is each part
implemented?".

The design is a **structural hypothesis**: it is declared before building
and corrected when construction contradicts it. It doesn't have to be
perfect; it has to exist and be honest about its uncertainties.

---

## Artifacts and location

Everything this skill produces lives in `titi_output/titi_map/` and is
**always versioned in git** (methodology rule: Tití artifacts travel with
the repo; if `titi_output/` is in `.gitignore`, flag it as a deviation).

```
titi_output/titi_map/
  titi-map.md                    ← source of truth, level 0 (domains)
  titi-map.html                  ← its visual projection
  titi-child-<domain>.md         ← level 1 of a domain (features)
  titi-child-<domain>.html       ← its projection
```

Golden rule: **the markdown is the source of truth; the HTML is a
regenerable projection**. Any structural edit happens in the `.md` and is
re-projected to the `.html`, never the other way around.

---

## Phase 0 — Mode detection (the only automatic step)

The ONLY thing this skill reads without asking is its own artifact:
check whether `titi_output/titi_map/` exists.

```
Does titi_output/titi_map/ exist?
├── NO  → CREATION mode  (Phases 1–3)
└── YES → EVOLUTION mode (see "Evolution mode" section)
```

**Forbidden in this phase:** scanning code, reading README, docs/, PRDs,
or any other project file. Reading the user's sources requires their
explicit consent (Phase 1). Reasons: there may be sensitive material,
scanning a large repo burns context before knowing what is needed, and
the current code is not always the desired source (in a redesign, the
code represents exactly what the user wants to leave behind).

---

## Phase 1 — Source of knowledge (creation mode)

The map is not invented: it is extracted. But **the user opens the door,
not the skill**. ALWAYS ask with the AskUserQuestion tool:

> Where does the knowledge to design your Tití come from?
> 1. **New idea** — nothing is written; I'll interview you
> 2. **Existing documentation** — give me the URL or path (brief, PRD,
>    README, specs from another methodology)
> 3. **The current code** — you authorize reading the project structure
> 4. **Another source** — describe it (e.g.: feature list, CSV, Jira
>    export)

Only after the choice is the indicated source read — and only that. Option
2 reads THE indicated source, not "everything that looks like
documentation". Option 3 is the explicit authorization to scan the repo.
Each option opens a processing gate:

**Option 2 → Gate A — High-level material** (brief, PRD, README, specs
from another methodology). Read the indicated source and PROPOSE the
complete map: identity, candidate domains, relationships, and open
hypotheses. The engineer corrects, they don't write from scratch. Tití
consumes upstream artifacts; it neither produces nor replaces them.

**Option 4 → Gate B — Feature inventory** (Jira list, CSV, backlog;
typical in large existing systems). Ask for the list and run the
clustering funnel:
1. Group the features by affinity of purpose into 5–9 candidate domains.
2. Explicitly flag **orphan** features (no clear domain) and **ambiguous**
   ones (fit in two) — don't hide them: they are the finding. They point
   to where the team mixes concepts today.
3. The engineer reviews and corrects the grouping before anything is
   drawn.

**Option 1 → Gate C — New idea: it only exists in someone's head.**
Conversational interview. Guiding questions (adapt, don't recite):
- What is this Tití and what is its particular purpose?
- What kind of Tití is it? (monolith, microservice, backend+front, POC...)
- What stays explicitly OUTSIDE? (platforms being consumed, third-party
  services, other company systems)
- What big areas or domains do you see? How do they talk to each other?
- Who uses it? (human or automated actors)

**Option 3 → Gate D — The code as source.** With authorization given,
read the project structure (folders, modules, services) and propose the
domains the code suggests. Warn that the code reflects what IS, not
necessarily what is WANTED: if the goal is a redesign, combine with
Gate C.

Gates can be combined if the user provides more than one source.

### Extraction rule (anti-hallucination)

**Never invent nodes or edges.** Every element of the map must come from
a source: a document, the feature list, or the engineer's own words. If a
relationship seems likely but you cannot verify it, it goes to the "Open
hypotheses" section of the `.md` — never into the graph as a fact.

---

## Phase 2 — Modeling

With the knowledge extracted, model in this order and validate each step
with the user:

1. **Identity**: the Tití's name, purpose in one sentence, type, users,
   and what stays outside its boundary.
2. **Nodes**: each domain with its purpose (one sentence) and its
   **"NOT its responsibility"** (the line that keeps domains from mixing
   — mandatory on every node).
3. **Edges**: each relationship with its meaning (what travels or what it
   implies) and its nature: synchronous, asynchronous, or cross-cutting.
4. **Open hypotheses**: the detected uncertainties, each with its urgency
   level (does it block some domain's design or can it wait?).

### Modeling discipline rules

- **Maximum ~9 nodes per map.** If modeling exceeds it, don't draw
  bigger: propose splitting. Either it's several Titís, or the domains
  need regrouping. A map that doesn't fit in human comprehension IS the
  diagnosis.
- **Features never appear at level 0.** Level 0 shows domains and their
  relationships; features live in the level 1 maps. A domain with 1
  feature is still a domain.
- **Tools/integrations are edges, not nodes** (e.g.: "tool: semantic
  search" is an edge from the domain to the external, not its own node).
- **Deliberate laziness:** only level 0 is generated up front. Each
  domain map (level 1) is created the first time someone works in that
  domain — never all of them in advance. At level 0, domains without a
  map are marked "map pending".

### Exit gate

Before generating any file, show the proposed map (identity + nodes +
edges + hypotheses) and ask: **"Is this your Tití?"**. Generate nothing
without explicit confirmation. If the user corrects, iterate on the
proposal, not on the files.

---

## Phase 3 — Artifact generation

Once the map is confirmed, generate the `.md` + `.html` pair.

### The markdown (source of truth)

Use the structure of `assets/reference-example.md`. Mandatory sections:
header with status (🟡 estimated / 🟢 validated) and version; **Identity**
(table); **Map** (Mermaid block as the universal fallback — GitHub renders
it); **Nodes** (purpose + NOT-responsibility); **Relationships** (table:
from→to, meaning, nature); **Open hypotheses** (numbered, with urgency);
footer with the maintenance rule.

### The HTML (projection)

**NEVER generate the HTML from scratch and NEVER write coordinates.** The
templates embed a **layout engine** that computes all geometry (zones,
radii, barycenter rail ordering, edge ports, clearance, labels).
Instantiate the level's template:
- Level 0 → `assets/template-parent.html`
- Level 1 → `assets/template-child.html`

and replace ONLY the `const graph` block:
- `meta`: titi, level, domain, domains[] (in order — assigns the accents),
  siblings[] (with active/map/pending state), sourceMd, version.
- `nodes`: id, type (`actor` | `child` | `external` | `artifact` | `ref`),
  name, sub, card (the hover card). Optional: `rail:"top"` on externals,
  `href` and `state` on level-0 domains, `dom` on references.
- `edges`: from, to, label, type (`sync` | `async` | `cross`).

Order the `child` nodes following the main flow (the engine places them in
that order). A feature from ANOTHER domain of the same Tití is modeled as
a `type:"ref"` node with `dom:"<owning-domain>"` — the engine paints it on
the bottom rail with its domain's accent. It is not an external: it lives
inside the Tití, outside this domain. The full contract lives in
`assets/layout-contract.md`.

Navigation conventions:
- Boundary label at level 1: `▞ <titi> ▸ <domain>` (parent dimmed, current
  domain in purple). It is a path, not a parenthood.
- Header breadcrumb: each ancestor is a link to its map.
- Sibling navbar at level 1: the active one highlighted; domains without a
  map dimmed with "map pending" and no link.
- Legend by level: "Tití domain" at level 0, "Tití feature" at level 1.
- All layout labels in **English**; card content may follow the project's
  language.

### Wiring protocol (parent ↔ children synchronization)

Creating or renaming a child map is NEVER a single-file operation. Every
time `titi-child-<domain>` is generated, update IN THE SAME operation:

1. **The parent's `.md`:** in the corresponding node's section, replace
   "map pending" with the link `[map](titi-child-<domain>.md)`.
2. **The parent's `.html`:** the domain node gains the `enlace` class and
   the `data-href="titi-child-<domain>.html"` attribute; its
   "map pending" text is replaced with "▸ open map".
3. **The new child's `.html`:** breadcrumb linking to the parent
   (`titi-map.html`), boundary label `▞ <titi> ▸ <domain>`, and a navbar
   listing ALL siblings with their real state: itself as active, siblings
   with maps as links, the rest as "map pending".
4. **The `.html` of ALL existing siblings:** their navbars must enable the
   link to the new sibling (it stops being "pending" for them too).
5. **Parent version and changelog:** increment the `titi-map.md` version
   and record the line (`- vN (date): expanded domain <domain>`).

Before closing, verify the network's integrity: every `data-href` and
every breadcrumb/navbar link points to a file that exists in
`titi_output/titi_map/`. A broken link is an artifact defect, not a
detail.

---

## Evolution mode (the map already exists)

If Phase 0 found `titi_output/titi_map/`, do NOT re-interview or ask for
sources: read the existing `.md` files (they are Tití artifacts — no
consent required) and **present the state** before asking what to do:

> Your Tití `<name>` already has a design (v<N>, <X> domains, <Y> pending
> maps, <Z> open hypotheses). What shall we do?
> 1. **Expand a domain** — create the feature map of a pending domain
>    (apply Phase 1 scoped to that domain and run the full Wiring
>    protocol: parent, new child, and the siblings' navbars)
> 2. **Adjust/iterate a domain** — edit its features, purpose,
>    NOT-responsibilities, or relationships
> 3. **Add a new domain** — model it (Phase 2) and check the ~9 node
>    rule: if level 0 exceeds it, propose splitting the Tití instead of
>    growing the map
> 4. **Validate hypotheses** — resolve open hypotheses with what was
>    learned building; move domains from 🟡 estimated to 🟢 validated
> 5. **Re-project** — regenerate the `.html` files from the `.md` files
>    (after manual edits or template updates)

Every evolution operation closes the same way: confirmation gate → update
the `.md` → re-project the affected `.html` → **increment the map version**
(v1 → v2) and add a changelog line at the end of the `.md`
(`- v2 (YYYY-MM-DD): <what changed and why>`). The git diff and the
document must tell the same story.

### Ownership doctrine (for the Tití ecosystem)

**This skill is the ONLY owner of the artifacts in `titi_output/titi_map/`.
Every structural mutation of the design goes through here.** The other
Tití skills consult it as a source of truth and gate ("which domain does
this feature/bug belong to?") and, at most, RECORD into it (e.g.: noting
a built feature in its domain's map) — they never restructure domains,
boundaries, or relationships. If another skill detects that the design has
gone stale (a feature that fits no domain), its duty is to stop and direct
the user to `/titi:design`, not to edit it on its own.

---

## Map maintenance

- If a new feature doesn't fit cleanly in a domain, the map is outdated or
  the feature is poorly delimited — in both cases, stop and review the map
  BEFORE moving on. (The other Tití skills use this rule as a gate.)
- When construction confirms a domain's structure, update its status from
  🟡 estimated to 🟢 validated.
- The map captures the system's slow layers (domains and boundaries change
  by quarter, not by sprint). If you are editing the map every week, you
  are mapping at the wrong altitude.

---

## Skill assets

```
skills/design/
  SKILL.md                   ← this file
  assets/
    layout-contract.md       ← zones, shapes, edge grammar, 9-node rule
    template-parent.html     ← level 0 template (domains)
    template-child.html      ← level 1 template (features)
    reference-example.md     ← canonical titi-map.md (agentic-rag-mcp case)
```