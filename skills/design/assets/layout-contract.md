# Tití Map — Layout Contract

> This contract makes every Tití map read the same way, in every project,
> at every level. The renderer (human or model) applies these rules — it
> never rediscovers the design. Templates: `template-parent.html` (level 0),
> `template-child.html` (level 1).

## 1. Canvas and zones

SVG `viewBox="0 0 1080 570"`. Fixed zones (deterministic placement — no
force layouts):

```
┌────────────┬──────────────────────────────┬────────────────┐
│  ACTORS    │   THE TITÍ (boundary card)   │  EXTERNALS     │
│  left rail │   children live inside       │  top + right   │
│  x ≤ 240   │   x: 270–740, y: 80–500      │  rail x ≥ 780  │
│            │                              │  ARTIFACTS     │
│            │                              │  bottom-right  │
└────────────┴──────────────────────────────┴────────────────┘
```

- **Actors** (who uses/triggers the Tití): left rail, vertically centered.
- **The boundary**: one rounded rect (`rx=22`) with the map's label at its
  top-left. Only children (domains at level 0, features at level 1) are
  placed inside it. **The boundary is dynamic**: its default is
  `x:270–740, y:80–500`, but with 5+ children it may expand up to
  `x:250–800, y:70–545` — it grows before nodes get cramped, never the
  other way around.
- **Title strip (reserved):** the first ~48px inside the boundary
  (`y: boundary-top → boundary-top+48`) belong to the boundary label
  ONLY. No nodes, no edge labels, and no edge paths may enter this strip.
  Route edges around it.
- **Externals** (consumed, not built): dashed rects on the top edge and
  right rail, outside the boundary. Max 4 per rail; if more, stack the
  right rail tighter before using the top edge.
- **Artifacts** (persisted outputs): solid rects, bottom-right corner.

## 2. Shape grammar (invariant across levels)

| Element | Shape | Style |
|---|---|---|
| Child of the Tití (domain / feature) | Circle r 44–54 | Purple stroke, purple-tint fill |
| External | Rect rx 12 | Gray dashed stroke, gray-tint fill |
| Persisted artifact | Rect rx 10 | Ink solid stroke, ink-tint fill |
| Actor | Circle r 46 | Ink stroke, panel fill |

Every node carries: name (mono, 13px), a sub-label (9.5px gray). Children
at level 0 additionally carry either `N features` + `▸ open map` (purple,
clickable, `data-href` to the child file) or `map pending` (gray italic,
not clickable).

## 3. Edge grammar (the semantics live in the stroke)

| Nature | Stroke | Meaning |
|---|---|---|
| Synchronous | Solid gray, arrowhead | Request/response, direct call |
| Asynchronous | Purple dashed, **animated flow**, purple arrowhead | Events, webhooks, batch |
| Cross-cutting | Dotted, faint, no arrowhead | Transversal concerns (auth "protects", "lives in") |

Every edge has a short label (9.5px). Tools/integrations are edges labeled
`tool: <name>` — never nodes.

## 4. Color and type tokens (from the Tití logo)

```
--papel  #F7F8FA   background (logo paper)
--panel  #FFFFFF   cards, header, footer
--tinta  #1B2032   ink navy (the tamarin) — text, artifacts
--gris   #5B6478   slate — externals, sub-labels, edge labels
--linea  #E3E6EE   hairlines
--morado #4B41D6   brand purple (the logo brackets) — children, async, active states
```

Type: display `Sora` (700/800 for wordmark), everything technical
`JetBrains Mono`. The header lockup is: monkey mark (embedded base64) +
`<Tití>` wordmark with purple brackets + breadcrumb.

## 5. Interaction (identical in both templates)

- Hover on a node: dim everything unrelated, highlight incident edges in
  purple, show the card (bottom-right) with **Purpose** and
  **NOT its responsibility** (and open hypotheses if any, flagged ⚠).
- Click on a level-0 child with a map: navigate to its child file
  (relative link). Nothing else is clickable inside the SVG.

## 6. Navigation chrome

- **Breadcrumb** (header): `.map / <titi> / <domain>` — each ancestor is a
  link to its file; the current segment is purple, unlinked.
- **Boundary label**: level 0 `▞ <titi>`; level 1
  `▞ <titi> ▸ <domain>` with the parent dimmed. It is a path.
- **Sibling navbar** (level 1 only): pill per domain; active = solid
  purple; no map yet = dimmed + "map pending", no link.
- **Legend** (footer): child-type label depends on level — `Tití domain`
  (level 0) / `Tití feature` (level 1) — plus external, synchronous,
  asynchronous (flows), cross-cutting.
- **Footer source line**: `projected from <file>.md · the markdown is the
  source of truth`. Always.

## 7. Density rules — one screen, no scroll

The viewBox NEVER grows beyond `1080×570` and the map NEVER scrolls: a
Tití map is legible at a glance or it is wrong. When a map gets dense,
apply these rules in order:

**a. Size children by density** (uniform radii within one map):

| Children in the map | Radius |
|---|---|
| 1–4 | r 44–54 |
| 5–6 | r 40–46 |
| 7–9 | r 36–42 |

**b. Place children on grid slots, not freeform.** Distribute inside the
boundary (below the title strip) as: 1–3 → triangle/column; 4 → 2×2;
5–6 → 2 rows × 3 columns; 7–9 → 3×3. Then nudge individual nodes toward
their main edges to shorten paths — but keep the gutters:

- ≥ 36px between node edges (circle to circle)
- ≥ 24px between any node and the boundary border
- ≥ 48px clear title strip at the top (rule in §1)

**c. Edge and label hygiene:**
- Edge labels sit at 40–60% of their path, never over a node, never in
  the title strip. If a label would collide, slide it along the path or
  shorten the text (the full meaning lives in the hover card).
- Cross-cutting (dotted) edges MAY drop their inline label entirely when
  space is tight — their meaning goes in the two nodes' hover cards.
- Curve edges around nodes; an edge crossing another edge is acceptable,
  an edge crossing a node is not.

**d. Degradation ladder** — apply in this order, stop when it fits:
1. Shrink radii to the density row (table above).
2. Drop node sub-labels (keep them in the hover card).
3. Drop cross-cutting edge labels (hover card).
4. Expand the boundary to its max (§1).
5. Still cramped or >9 children? **That is the split signal** (§8 rule 1):
   the map is not too small — the Tití is too big. Propose splitting.
   Never enlarge the canvas, never allow scroll.

## 8. Hard rules

1. **~9 nodes maximum per map.** Exceeded → split the Tití or regroup
   domains. Never draw bigger.
2. **All layout labels in English.** Card content may follow the project's
   language.
3. **One `.md` ↔ one `.html`**, same base name, both in
   `titi_output/titi_map/`, always versioned.
4. **Never restyle.** New needs (a theme, a new node type) are template
   changes shipped with the plugin — not per-map improvisation.

## 9. File naming

```
titi-map.(md|html)              level 0
titi-child-<domain>.(md|html)   level 1   (domain in kebab-case)
```