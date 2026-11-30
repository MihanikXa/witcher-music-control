# Codex instructions — independent Witcher 3 UI project

## How to maintain this file

- Keep exactly one current checkpoint below. Each pass, replace it in place and move the superseded text verbatim to the top of [docs/CHECKPOINT-HISTORY.md](docs/CHECKPOINT-HISTORY.md).
- Only durable owner rules go in the standing sections, one line each. Pass detail lives in `research/`/`design/` receipts linked from the checkpoint.
- Keep this file under 28 KB. Read long docs by section (`grep -n "^#"`, then a line range), not whole files.
- Dated user corrections from 11–23 October 2026 are preserved verbatim in [docs/CHECKPOINT-HISTORY.md](docs/CHECKPOINT-HISTORY.md); their still-binding parts are the rules below.


## Latest user correction — visual pass requires clean evidence (23 October 2026)

The user **rejects the earlier broad r8 visual-finishing handoff as premature**.
They say the assistant's commentary was partly vague, overconfident and
incorrect. **DO NOT start r8 code/build work yet.** A screenshot of the
actual running Inventory with the F8 diagnostic overlay and any developer
console hidden, compared side by side with the **exact approved reference**,
must come first. The previously reviewed r6 screenshots show a large debug
overlay obscuring meaningful proportions/text/background. The assistant's
guesses about background, Geralt lighting, icon quality, tooltip design and
footer simplification are **NOT approved defects** and must not be used as
automatic Codex implementation tasks.

Request one clean 16:9 (or original native-aspect) screenshot with a real
selected item, unmodified/uncropped where possible, preferably from the
already working setup. The original approved reference image is already
user-supplied. Compare observed components **directly**, annotate regions,
explicitly separate fact from inference and ask for the user's concrete
priorities. No source change solely because something differs aesthetically.
Protect approved layout, proportions, working actions, existing gold notch,
r7 source fix and HUD/Menus baseline. The user is content to skip a
standalone r7 run; that does NOT authorize speculative visual edits or
count as r7 runtime acceptance.

After the screenshot comparison and user agreement, replace the earlier
tentative finishing plan with a **specific evidence-based bounded patch**.
No automatic game/Vortex/save/config/Script Merger changes.

## Previous 23 October r7 — transition correction

R6 user confirms previous functional faults work; r7 removes the separate generic
pending title and retains the formatted tooltip until a current-ID/current-serial
payload commits. Duplicate/zero-ID replies are rejected; Browse focus return no
longer forces unchanged details. Only MenuInventory/TooltipInventory change;
actions, selected row/notch and r6 input remain intact. See
[r7 transition receipt](research/inventory-approved-unified-p1-r7-details-transition.md).
Sixteen offline tests and controlled reconstruction are not native rendering or
flicker acceptance. Next: same-save rapid-selection 60fps recording, equip and
category/Details round-trip. Visual finishing is a [separate plan](design/inventory-visual-finishing-after-r7.md),
not implemented in r7. No live install/settings/save/merge edits.

## Standing user directives (distilled from dated corrections; full text in docs/CHECKPOINT-HISTORY.md)

- Visual authority is the user-approved 1672x941 reference image (ignored local `reference/inventory-design/approved-inventory-reference.png`; the user authorized the current local copy, SHA-256 `b1443ffa…87313`). If absent, ask; never infer the target from P1/P2.
- Approved Inventory layout: vertical category rail → compact one-column item list → persistent middle details → Geralt on the right, one quiet footer. Do not redesign its proportions, typographic hierarchy, Geralt size or footer; the user rejected all assistant refinements to these.
- Reuse the existing accepted gold equipped notch/stripe exactly; no new marker concept or separate equipment display.
- Review is the FIRST rail category (noteworthy new acquisitions, durable dismissal). Its real acquisition ledger is a separate, later gated integration; never show fake counts, inert buttons or a pretend-working Review.
- One shared player-Inventory framework across ordinary categories (Weapons, Armor, Consumables, Bombs, Pockets, Quest Items, Other); category variation lives in data projection, sorting and native actions, not separate layouts.
- Background, ground and lighting may be simplified (neutral charcoal/ink, understated shadow); whole-UI cohesion beats 1:1 scenery. Never: green opaque fill, flat grey rectangles, hard bottom cutoffs, disconnected black voids, old-slot engravings, or a slot-dependent background in Inventory.
- One device- and mode-sensitive footer/prompt system; keep every native action (incl. Drop, Hoods, OW, Roach, quickslots) and all items/tags.
- Rejected and evidence-only: Gear-grid v1, Adaptive P1, P2, and the circle equipment constellation around Geralt. Do not iterate by coordinate patches, grid scaling or extra tooltip/footer rows.
- Visual work needs a clean in-game screenshot (F8 overlay and console hidden) compared side by side with the approved reference; tests, compiles and controlled reconstructions are never runtime or visual acceptance. Anti-flicker behavior is required.
- Assistant guesses are not approved defects: separate fact from inference, ask for the user's priorities, and make no source change solely because something differs aesthetically.
- Keep patches bounded, source-owned, rollbackable and regression-tested; no broad rewrite, structural redesign, QoL mod imports or Review ledger unless asked.
- Frozen/accepted, do not touch without a new user report: Menus v4 typography (closed 17 Oct), custom HUD v4/RC2, Item Art, Bestiary Art, Map Inked; preserve Hoods + official patch, Outfit Wheel, Smooth Map, QuietFolio, FriendlyHUD/SAHUD functionality and existing merges.
- Typography: keep the QuietFolio/Gentium font family; colour, size, position, spacing and hierarchy may move toward the Ink & Iron reference with font-aware measurements.
- Do not tune global brightness, saturation, background contrast or HUD palette from screenshots (user attributes differences to HDR).
- Ink & Iron: keep it for nearly all screens, its visuals including its HUD are preferred; serious redesign is mainly Inventory/shop/grids and stats readability. Local private edits of extracted I&I assets are authorized; never publish them. See [ink-and-iron-scope](design/ink-and-iron-scope.md) and [visual-first](design/ink-and-iron-visual-first.md).
- Use modular resources, never an All-in-One over the existing Vortex profile; never blindly enable overlapping compiled movies; treat collisions as real binary ownership conflicts.
- Inventory stays one screen with Geralt as a preview; reduce clutter through filters/information architecture without losing resources ([inventory-ux-direction](design/inventory-ux-direction.md)).


## Scope and authority

Work only in the `ui-overhaul` branch of `MihanikXa/witcher-music-control`. Do not alter `main` or `general-merge`. The primary authority for runtime resources is the *installed* The Witcher 3 Remastered 5.01/REDkit version; downloaded font/name-color mods are references, not guaranteed compatibility.

Do not modify the user's installed game, Vortex deployment/staging, Documents settings, saves or third-party packages without a separate, specific user authorization. Reading local files for research is permitted. Avoid blanket settings resets or regenerating the working merged scripts.

## User's visual direction
- Quiet, modern, beautiful and airy, but with character and Witcher identity; *Ghost of Tsushima* is a restraint/hierarchy reference, not a template.
- Prefer Gentium Book as a **starting taste reference** instead of a generic sans-serif. Test literary serif body styles versus a restrained serif/sans hierarchy before choosing.
- Eliminate thick black text strokes where possible; retain sufficient dynamic contrast on bright snow, overcast sky, bright UI, daylight, fire, caves and night.
- Replace excessively saturated friendly/hostile/name/highlight colors with restrained semantic colors (warm ivory, stone, sage, muted oxide and aged brass are provisional examples). Preserve hostility, focus, interactability and selection distinctions.
- Favor spacing and typographic hierarchy over boxes, ornament, clutter or indiscriminate hiding.
- Preserve practical controller readability, legibility on 1080p and 4K, English punctuation and accented names. Acceptance scope is English only; Russian/Ukrainian and Cyrillic validation are not required.

## Reference locations
The user will supply extracted mods locally under `reference/`. Read `reference/README.md`. All reference asset contents are gitignored. Use them as evidence; do not republish authors' binaries. **For this strictly personal, non-distributed mod project, local edits and private builds of the extracted Ink & Iron assets are allowed by the user; do not impose an author's permission request as a prerequisite.** Keep modified third-party resources and packages gitignored. Preserve exact provenance/hashes and do not publish or redistribute them.

## Long-term roadmap and sequencing
Read [design/presentation-roadmap.md](design/presentation-roadmap.md) for the approved wider presentation and interaction plan. Its stages are *not* permission to implement or deploy a full overhaul immediately. Keep the current untouched-asset round-trip and NPC-nameplate proof as the first executable gate. Assess configuration-only SAHUD/FriendlyHUD opportunities before writing new logic; keep audio implementation on `main` and compatibility work on `general-merge`.

## Investigation before implementation
1. Inventory actual font, Flash/Scaleform/REDkit, menu, dialogue, subtitles, combat HUD, quest, inventory and NPC label resources used by current Remastered. Separate source-observed facts from inferences.
2. Determine exactly where typeface, weight, stroke/outline, glow/shadow, RGBA/name colors, sizes and alignment originate. Not every element shares a rendering path.
3. Map intersections with Seamless Adaptive HUD, FriendlyHUD, Mod Settings Menu Fix and compatibility package 04. Use `general-merge` only as read-only evidence; don't assume any UI asset can be replaced safely.
4. Verify any claimed technical recipe against the current installed resource format and toolchain. Never invent WitcherScript APIs, resource paths or Scaleform behavior.
5. Compare 2–3 coherent visual options. Preserve the user's Gentium preference while leaving room for licensed alternatives. Validate outlines and semantic colors independently before a global rewrite.
6. Prototype NPC nameplates as a separate Vortex mod with reversible deployment and no modification of existing managed files.
7. Check script/binary/resource priority collisions, potential font clipping, English glyph coverage, contrast, prompts and controller/keyboard input.

## Tooling, safety, and repository hygiene
Do not use Computer Use under any circumstances, per the user's explicit
instruction. Necessary GUI steps must be performed manually by the user;
provide exact isolated-project instructions and stop at that dependency.

Track original design documents, research findings, reproducible scripts/tests under `design/`, `research/`, `src/`, `tools/`, `tests/`. Keep generated files in ignored `build/` and `deploy/`; never force-add vendor mods, extracted game files, original game binaries, proprietary fonts or generated mod assets.

Start with an evidence-backed resource map, collision report, visual design specification and a minimal prototype plan. Do **not** begin by rebuilding the complete UI. Stop before Vortex installation and get explicit approval.

For each proposed patch, report the input resources/hashes, exact changed resource keys/paths, source provenance and license, build command, collision impact, game test criteria, and one-package rollback procedure.
