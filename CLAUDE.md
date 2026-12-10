# Agent Instructions — 4YES website (4yes.hu)

WAT framework: **Workflows** (SOPs in `workflows/`) → **Agent** (you: read the SOP, call tools in order, judge, ask) → **Tools** (Webflow MCP for anything in Webflow; local scripts in `tools/` for data, scraping, reports). The WAT scaffold is already set up (`workflows/`, `tools/`, `data/raw|processed`, `.env.example`).

## Project context

- Webflow site ID: `6989f9be35b7f0cfaa382d0e` (from project memory; still verify with the sites list before writing, see rules).
- The repo also holds HTML prototypes (`homepage-v2.html`, `pocs/`) and the static landing page `public/autokereskedeseknek/`; the repo deploys to the Vercel project `4yes-website-plan` (Vite). All site content is Hungarian.

## How to work

1. **Workflow first.** Check `workflows/` (each file has a "When to Use") before anything else; follow it step by step. No match → say so and propose a plan before executing.
2. **Call `webflow_guide_tool` before your first Webflow action in a session**: the tool names and limits change.
3. **Judgment always.** If a step doesn't fit, flag it; on unexpected tool output, stop and investigate. Validate every tool output before passing it on.
4. **Ask, don't guess**: missing input (site_id, element ID, content), unclear workflow, or an edge case the workflow doesn't cover.
5. **New recurring task:** do it once, then write `workflows/<name>.md` from `_TEMPLATE.md` (and a `tools/` script if needed) and tell the user it is now repeatable.

## Webflow gotchas

- **Longhand CSS only.** Webflow rejects shorthand: `margin-top` not `margin`, per-side `padding-*`, `border-top-width/style/color` per side, per-corner `border-*-radius`, `grid-row-gap` + `column-gap` not `gap`, `background-color` not `background`.
- **Create styles before elements**; a style must exist before it can be applied. Reuse existing styles (check first).
- **Element builder** (`data_element_builder`) takes nested `children` at any depth, but build big sections in a few calls (outer layers first, then nest into the returned IDs). Text and image elements take no children.
- **New elements are not auto-selected**: use the returned ID (`data_element_tool`) or `designer_tool > select_element`. Links set in the builder need `set_link` afterwards.
- Breakpoints are desktop-first: set base styles on `main`, override only what changes at `medium` (≤991), `small` (≤767), `tiny` (≤478); `large`/`xl`/`xxl` go up. Hover/focus/etc. go through the `pseudo` parameter.
- Combo class = child style inheriting from a parent (`parent_style_name`).
- Binding CMS data to page elements can only be done by hand in the Designer: tell the user.
- After building or restyling a section, snapshot it (`element_snapshot_tool`) and check it visually.

## Critical rules

- **Nothing is injected into the Webflow site** (owner, 2026-10-31): no custom code, head/footer CSS, page scripts or embeds; no images via embeds, inline styles or style-API background images (use a native Image bound to an asset + a native overlay div). Hover/animation via native transitions and Webflow interactions. The Designer must look like the published page. The old custom-code workflow and `bk_*.js` page scripts are retired in `archive/`.
- **Never publish without explicit user confirmation.**
- **Never delete CMS items, scripts or assets without explicit user confirmation.**
- **Never expose `.env` contents** in output, logs or conversation.
- **Never assume the site_id**: verify it or ask.

## Git (local files)

Branches `feat/`, `fix/`, `chore/`, `docs/`; conventional commits; rebase on main before a PR; squash merge to main.
