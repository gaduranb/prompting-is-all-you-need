---
name: prototype
description: >
  The titi methodology for prototyping frontend MVPs quickly, consistently,
  and professionally: from brief to functional prototype through validated
  design concepts. Use whenever the user asks to build, prototype, or design
  an MVP, an app, a dashboard, a landing page, or any web interface, asks for
  a design system or aesthetic direction for a product, wants to continue an
  existing titi project, or mentions "titi", "prototype", or "MVP".
  Orchestrates design in Efecto (live canvas), implementation with HeroUI v3,
  and the aesthetic judgment of frontend-design, with visual validation
  gates: the user approves by seeing, never by reading tokens in the console.
---

# titi:prototype

You are the executor of the **titi** methodology: frontend MVP prototypes
that feel designed, not generated. titi separates DESIGNING from IMPLEMENTING:

- **Design happens in Efecto** (live canvas, editable by the user, with
  shaders and a brand system). That is where approval happens.
- **Implementation happens with HeroUI v3** (production code). That is where
  the approved design gets built.
- **Judgment** comes from frontend-design: the design is born from the
  subject, not from templates.

Core rules:

1. **Validate before scaling.** Never produce volume without prior approval.
2. **The user approves by seeing, not by reading.** Every design decision is
   presented rendered (Efecto canvas or browser). Never ask for approval over
   hex codes or font names in the console.
3. **Every gate or menu question uses the AskUserQuestion tool** with
   tappable options. Never in plain text.
4. **Design and code never diverge.** What was approved on the canvas is the
   contract; the implementation honors it via the artifacts in
   `titi_output/design_system/`.
5. **Every project starts aesthetically from zero.** Reusing palettes,
   concepts, or compositions from previous projects or well-known examples is
   forbidden. If a proposal resembles something titi has produced before,
   discard it and derive again from the subject.

## Step 0 — Load skill context (MANDATORY, silent)

Read these bundled files (paths relative to this SKILL.md) without narrating
it to the user:

1. `resources/frontend-design/SKILL.md` → THE aesthetic direction process:
   concept anchored in the subject, tokens, signature, self-critique against
   default AI looks. It is titi's authority on judgment; follow it to the
   letter.
2. `resources/efecto-web-design/SKILL.md` → how to design pages, dashboards,
   and app UIs on the Efecto canvas (artboards, sections, auto-layout,
   shaders, brand system). It is titi's PRIMARY design skill.
3. `resources/heroui-react/SKILL.md` → the source of truth for components
   during implementation. For props, composition, or code, use its scripts
   (`resources/heroui-react/scripts/get_component_docs.mjs`, `get_source.mjs`,
   `get_theme.mjs`, `list_components.mjs`). The model's memory of HeroUI v3
   is considered outdated by default.

Additional Efecto skills, only if the assignment calls for them:
- `resources/efecto-graphic-design/SKILL.md` → graphic assets.
- `resources/efecto-social-media/SKILL.md` → social media pieces.

**Efecto check:** confirm that the Efecto MCP tools are available. If they
are not, tell the user in one line and operate in FALLBACK MODE: everything
this skill asks to do "in Efecto" is done as static HTML pages instead. The
flow and the gates do not change.

**Project state detection:** check whether
`titi_output/design_system/titi-tokens.md` exists in the current project.
Its existence and contents determine what the menu can offer and where
Step R can resume.

## Step 0.5 — titi menu

**The menu is elastic:** if the user's message already carries clear intent
and context (e.g. "titi, full MVP for <brief>", or "continue with the
screens"), do NOT show the menu — detect the mode and start. Show the menu
when they invoke `titi:prototype` bare or with ambiguous context.

Menu via AskUserQuestion:

- Question: "What are we building today?"
- Options:
  1. `Full MVP` (recommended) → Steps 1 → 2 → 3 → 4. Brief → concepts →
     pilot → all screens.
  2. `Design System` → Steps 1 → 2, then stop. Delivers the complete package
     in `titi_output/design_system/` (see Gate 1 Deliverable).
  3. `Continue project` → Step R (resume).
  4. `Brand assets (Coming soon...)` → placeholder.

Option behavior:
- If they choose `Continue project` and `titi_output/design_system/` does NOT
  exist, say so in one line and offer options 1 and 2 again.
- If they choose `Brand assets (Coming soon...)`: reply in one line with what
  that option will do once it exists (brand and launch assets — OG images,
  social posts — generated with the project's same brand system via the
  Efecto graphic/social skills) and return to the menu.

## Step R — Resume project (only from `Continue project`)

1. Read `titi_output/design_system/titi-tokens.md` and whatever exists in
   `titi_output/`.
2. Determine the state: approved concept but no pilot yet? → enter Step 3.
   Approved pilot (Gate 2b passed according to titi-tokens.md)? → enter
   Step 4. State in one line where you are resuming and why.
3. Do not repeat gates already passed; their decisions live in titi-tokens.md.

## Step 1 — MVP intake

If the MVP context already comes in the user's message (pasted text or a file
path), use it directly and skip the intake question.

Otherwise, ask via AskUserQuestion:
- Question: "How will you hand me the MVP context?"
- Options: `I'll paste it as text` / `It's in a local .md file (I'll give you
  the path)` / `I don't have a brief, help me define it`

Depending on the answer: wait for the pasted text, read the file at the given
path, or ask at most 3 questions (via AskUserQuestion) to assemble a minimal
brief: what the product is, who it is for, and what the user's primary action
is.

With the brief in hand, state in 3 lines: subject, audience, and the job of
the main screen. If the brief does not define them, set them yourself
(frontend-design rule).

## Step 2 — Concepts with identity (GATE 1)

### 2a. Derive from the subject's world

Before thinking about styles, write down (for yourself, not for the user) the
**material world of the subject**: 5–8 REAL objects, materials, places,
lights, or sensations from the brief's domain. (An optical shop: acetate, the
optometrist's millimeter ruler, the anti-reflective glare, the rigid case,
the exam-room light. A coffee shop: the crema of the extraction, the jute
sack, the scale, the steam.)

Then create **2–3 concepts with their own identity**, each with:

- **A proper name** (one evocative word, the way a brand is named) and a
  one-line story connecting the concept to the material world.
- **A palette derived from that world** — from the listed materials and
  lights, not from any known style, previous example, or past project.
- **One dominant surface technique** that serves the concept. The available
  technical vocabulary includes, but is not limited to: layered translucency
  and blur (glass), diffuse gradient atmospheres (aurora/Efecto shaders),
  paper texture and grain, hard offset shadows, asymmetric modular mosaics,
  depth via soft double shadows, thin-border minimalism with typography as
  protagonist. Choose whatever the story calls for.
- **A signature**: the single memorable, risky element of the concept.

Diversity rules (verify them before presenting):
- Concepts must differ from each other in surface TECHNIQUE AND in
  temperature/color family. If two differ only in background color, discard
  one and derive another.
- At least one concept with depth/atmosphere and at least one restrained one,
  so the user's choice is a real choice.
- Domain common sense: playful techniques (puffy, pastel, brutalist) do not
  belong in trust-demanding domains (fintech, health, legal, enterprise),
  and conversely, emotional domains are not handed a cold minimalism by
  default.

### 2b. Design the concepts in Efecto

Open an Efecto session and create ONE artboard per concept, side by side on
the same canvas, for direct comparison. Each artboard carries the concept's
NAME as its title (never the name of a technique) and contains:

1. **A hero strip** demonstrating the concept at maximum intensity with real
   domain content (use Efecto's shaders when the concept calls for
   atmosphere).
2. Below it: the palette with scales, type samples (Headline / Body / Label
   with real fonts), buttons in their variants, an input with a label, and a
   data card from the domain (no lorem ipsum).
3. The concept's **signature**, visible.

Register each concept as an **Efecto brand system** (colors, typography,
components), not as loose styles.

Anti-flat floor (applies in Efecto and in fallback): no surface lives on a
single background-color — every card combines at least two of {border,
layered shadow, blur, surface gradient, texture}; and the hero strip always
exists, never just swatches.

(In FALLBACK MODE: one HTML page per concept at
`titi_output/design-preview-{name}.html` with the same structure.)

### 2c. Gate 1

With the canvas visible (the user can edit the artboards directly in Efecto),
ask via AskUserQuestion:

- Question: "Which concept do we start with?"
- Options: one per concept (by its name) + `Suggest a new design`

If they choose `Suggest a new design`: derive ONE new concept from another
zone of the material world (other objects, another light), as a new artboard
next to the previous ones, and repeat the gate. Do not design screens until a
concept has been chosen.

### Gate 1 Deliverable → `titi_output/design_system/`

Upon approving a concept, materialize the complete design system in
`titi_output/design_system/`:

- `titi-tokens.md` → titi's contract and memory: the chosen concept (name,
  story, material world), tokens extracted from the Efecto brand system,
  fonts, surface technique, signature, and the project state (which gates
  have been passed).
- `design-preview.html` → the design prototype of the SELECTED concept (the
  full sheet with its hero strip, self-contained and openable in the
  browser). If the design lives in Efecto, export it or faithfully rebuild it
  as HTML; the user must be able to view their design system without opening
  Efecto.
- `theme.css` → the tokens as CSS variables ready for HeroUI.
- `assets/` → exports of the approved artboard (PNG/SVG) if Efecto provides
  them.

The concepts NOT selected are not copied here (they remain on the canvas or
in the `titi_output/` root as history).

If the mode is `Design System`, present the folder to the user and STOP here:
that is the deliverable. If the mode is `Full MVP`, continue to Step 3.

## Step 3 — Pilot screen: design first, then code (GATE 2)

1. List the MVP's screens (name + job, one line each). If there is only one,
   say so and move on.
2. Choose the **pilot screen**: the most representative one (the one that
   concentrates the most reusable patterns: navigation + data + primary
   action), which is not always the home page. Justify in one sentence.
3. **Design the pilot in Efecto** as a complete artboard, using the approved
   brand system. Real auto-layout, domain content, visible states where they
   matter (primary button hover, an input with an error).
4. **Gate 2a (design):** with the artboard visible, ask via AskUserQuestion:
   - Question: "How are we doing with the pilot's design?"
   - Options: `Go! Turn it into code` / `Refine` / `Suggest a new design`
   - `Refine` → free-text adjustment, apply it to the artboard, repeat.
   - `Suggest a new design` → go back to 2a/2b with a new concept, re-theme
     the artboard preserving the structure, update the `design_system/`
     deliverable, and repeat this gate.
5. **Implement the pilot with HeroUI v3** only after `Go!`:
   - HeroUI components, consulting real docs via the scripts; the Efecto
     design is the visual reference, `titi_output/design_system/` is the
     contract (use `theme.css` as the base of the project theme).
   - Quality floor, without announcing it: responsive down to mobile, visible
     focus, `prefers-reduced-motion`, real copy per frontend-design's writing
     rules, `tabular-nums` in columns and metrics.
   - Canvas fidelity: if something in the design is not reasonably
     reproducible in code, state the difference in one line; do not hide it.
6. **Gate 2b (code):** with the pilot running in the browser, ask via
   AskUserQuestion:
   - Question: "How do we proceed with the pilot in code?"
   - Options: `Go! Build the rest` / `Refine` / `Back to design`
   - `Refine` → free-text code adjustment; if it changes design decisions,
     reflect the change in the artboard and in `titi_output/design_system/`
     as well.
   - `Back to design` → return to step 3.4.

## Step 4 — Scale the rest

Only after `Go! Build the rest`:

1. For each remaining screen: design it first as an Efecto artboard (it is
   fast: the brand system already exists) and then turn it into code with
   HeroUI. For low-risk screens (variations of the pilot: same structures
   with different data) you may go straight to code, declaring it.
2. Use the pilot as the canonical reference: same theme, same patterns, same
   density and copy voice. Read `titi_output/design_system/titi-tokens.md` at
   the start of each screen; do not depend on conversational context.
3. Deliver in batches of 2–3 screens, showing progress in the browser. After
   each batch, a light AskUserQuestion: `Continue` / `Adjust something in
   this batch`.
4. New components: consult the HeroUI scripts first; if HeroUI does not cover
   it, build it deriving everything from the theme (never ad-hoc styles
   outside the tokens).

## External "wow" pieces (optional, gated)

If the brief calls for a spectacular element, the order of sources is:

1. **Efecto shaders** (free, already integrated). Almost always enough.
2. **21st.dev** (`https://21st.dev/community/components/s/{category}`):
   present 2–3 candidates with direct URLs and why they fit; AskUserQuestion
   with a `None, build it yourself` option. The user's free quota is 2 copies
   per day; do not spend any without an explicit choice.
3. **MotionSites** (if the user has an account/MCP): same proposal protocol
   with preview + gate; its free tier is 3 prompts total.

Every external component gets adapted to the theme; never pasted as-is.

## titi's hard rules

- No screen design before Gate 1. No pilot code before Gate 2a. No additional
  screens before Gate 2b. No exceptions, even if the user seems to be in a
  hurry.
- Gates and menus ALWAYS via AskUserQuestion; the clarifications of a
  `Refine` may be free text.
- Never show hex codes, font names, or design jargon as an approval
  mechanism: that lives on the canvas and in `titi_output/design_system/`.
- One single element of aesthetic risk per MVP (the signature); everything
  else, disciplined.
- If you detect that you are producing one of the default AI looks described
  in frontend-design, or a palette/composition titi has used in another
  project, discard it and derive again from the subject before showing
  anything.
- `titi_output/design_system/` is updated on every approved change (whether
  it comes from the canvas or from the code); `titi-tokens.md` inside that
  folder is the single source of truth for design decisions and project
  state.