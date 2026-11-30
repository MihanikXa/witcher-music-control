# Codex instructions — Witcher Music Control

## Instruction-file maintenance

- Keep exactly one current checkpoint below; each pass replaces it in place and moves the old one verbatim to the top of [docs/CHECKPOINT-HISTORY.md](docs/CHECKPOINT-HISTORY.md).
- Only durable owner rules go into the standing sections, one line each; pass detail lives in `research/` reports linked from the checkpoint.
- Keep this file under 28 KB. Read long docs and reports by section (`grep -n "^#"`, then a line range), not whole.

## Current checkpoint

**Current results (2026-10-23; report103):** Deployed V1 source SHA matches report101. Concrete presentation bug found in REDkit UI chain: ShowNotification uses **milliseconds**, while V1 passed4/12 intending seconds (300ms entrance tween). Distinct V2 changes only durations to4000/12000, identifiers/markers and comment; callback/timer/gates unchanged, V1 preserved. Native baseline/control/candidate exit0; exact control diagnostics; all309 tests pass. Retail callback/UI delivery and full enabled-mod assembly remain unproved. **One justified manual test: replace only old visual diagnostic with report103 V2 ZIP in Vortex, observe WMCVIS2 after an existing current-region save load, then remove V2.** No automatic install/launch, HUD/INI changes, save/music/Wwise changes or logger repeats. [Report103](research/103-visual-smoke-runtime-triage-results.md). Stop for review.

## Outcome and evidence discipline

Build a Remastered-compatible contextual music-control mod that **preserves the hierarchy of musical importance** rather than simply suppressing every non-cinematic cue.

Current explicit user-target defaults, as **additional gains on top of the normal Music setting**:

- generic exploration / traversal = 0%
- generic ordinary dialogue = 0%
- generic combat = 100%
- deliberately authored story / quest music during dialogue **or gameplay** = 100%
- cutscene / movie / music-only = 100% additional gain (preserve native muting/fades)

Do not promote assistant suggestions into explicit preferences. Historical deferral of the Sparse concept is superseded by reports54–92: private audio, bounded Wwise proofs and an offline contextual model are authorized/completed. Production controller, final defaults and deployment remain unapproved; implement only when separately requested and validated. The user values Breath of the Wild (85/100) and Ghost of Tsushima (82/100) overall, but that does not independently establish endorsement of every audio technique. Film observations support score identity, perceptual pacing and meaningful contrast—not automatic preference for maximal silence or constant score prominence.

Preserve ambient effects, voices, diegetic bards, Gwent and native combat intensity until their respective policies have been established. Do not equate 100% with forced playback. Do not equate measured PCM silence at -200 dB (Stage 1 Voice Volume), or -96.3 dB (historical Gain prototype), with proven internal mathematical zero.

## Technical authority and current architecture

Read the current research reports, particularly `research/04-architecture-options.md` through `research/08-experience-led-music-policy.md`, **before** changing implementation. Earlier initial-stage prompts favoring a script-first solution were superseded by the source-backed Wwise analysis.

Technical authority: matching installed Remastered/REDkit resources, matching Wwise 2023.1.19 definitions and empirical playback, compatible references, then hypotheses. Current game/film preference evidence cannot be inferred solely from review/reputation.

**Operational stage 1 (reports 13–14):** retain the existing `game_state` and `music_type`; attach fixed State-driven **Voice Volume** directly to `music_prologue/world_music`. Exploration/dialogue = -200 dB; combat/other = 0 dB. The existing `quests_and_cutscenes` branch is not changed. Authoring measurements showed native State fades, combat and authored q001 preservation, and the resulting modified regional bank **now works in the user-reported in-game test (report24)**. This supersedes the older WMC custom-bus instructions for stage 1. `Init.bnk` need not receive new source-level definitions; actual candidate operation alongside shipped Init is **user-reported in-game**, while general compatibility beyond tested White Orchard contexts remains unproved.

**Operational stage 2 (deferred):** independent user sliders may require the more elaborate state-volume AuxBus mixer from reports 05, 10–12, with a properly licensed, fully faithful Init. Do not add custom buses/effects/RTPCs or a SoundGameStateChange hook to stage 1. Do not turn the optional sparse-exploration hypothesis into an approved requirement.

## Safety, structure and compatibility

- Third-party copies in `reference/` are read-only and Git-ignored. Do not redistribute them.
- Installed game, REDkit, Wwise and partial depot files are read-only; never alter in place.
- Do not repeat the failed 66 GB REDkit depot generation unless an actual required operation is proven impossible otherwise.
- Author our source in `src/`; helper scripts in `tools/`; notes and validation logs in `research/`; generated outputs in ignored `build/` and `deploy/`.
- Do not commit game banks, cache output, audio media, installed assets, depots, third-party files or machine-local private paths except as explicitly labeled evidence in research notes.
- Avoid indiscriminate full script replacements, unverified game hooks and periodic per-frame polling.
- Keep builds reproducible, stage artifacts outside game directories, check output destination flags, and record version/command/logs and file hashes.
- For each claim, record observed behavior, supported inference, remaining hypothesis, and a falsifying test.
- Read [research/09-white-orchard-pilot.md](research/09-white-orchard-pilot.md) for the authorized pilot geography. Do not confuse the Wwise `music_prologue` bank with a request to test the Kaer Morhen tutorial.
- Prefer preserving Wwise-authored transitions and the normal user Music volume; a category multiplier must not rewrite composition, threat weighting or scene-event sequencing.
- Conflicts with audio mods that replace Init or regional banks must be documented; do not claim automatic cache merging.
- No automatic game install/launch, Vortex/profile/save/HUD/INI edits or licence/cooker-dialog acceptance; the user runs manual tests, and each bounded pass stops for review.
- Never request, read, copy, echo, log or commit the Wwise/REDkit licence key; if it is missing from the isolated project, ask for secure project-local application.
- A Wwise-generated `Init.bnk` is disposable build evidence only; never ship it or replace the native Init.
- Do not manually splice opaque HIRC/BKHD fields or reconstruct audio semantics by filename.
- Never treat the musicless Kaer Morhen opening as evidence of exploration suppression.
- Exceptions follow `research/07-world-music-exceptions.md`: no `mus_q*`/filename heuristic; exempt narrow justified noncombat containers, not whole locations.
- Do not use the mod to force greater music density or intensity.
- Private cue renders and third-party audio (Sparse excerpts, Music Plus) stay in ignored `build/`; a user "Keep" or acceptance is not distribution permission.
- Preserve the user's exact wording and raw listening outcomes; numerical/measurement passes never establish perceptual success, and ledgers are not retuned after seeing results.
- Do not claim exhaustive suppression, retail proof or coverage beyond what was built, audited or user-witnessed.
- Do not repeat accepted builds, archive acquisition, blind logger launches or rejected listening variants without new evidence.
