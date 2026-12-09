---
title: PLR 1.0 migration W0 - pin and rename map (backlog 7167)
description: 'W0 of the PLR 1.0 migration: the PLR pin this tree uses, which PLR tree each import path targets, a rename table with file:line usage and verified/unverified status, and a re-probe of the phase-2 plan assumptions. Read-only; no code changed.'
status: draft
task_id: 261209_ci-pins-dead-code-plr1-w0
---

# W0: PLR pin and rename map (backlog 7167)

Scope: inventory only. No code changed. Base origin/main c12baf62 (branch sprint182/7167-plr1-w0).
Re-inventoried against THIS tree, not the pre-#184 branch the plan was written on.

## 1. The pin this tree uses

- `.gitmodules`: `external/pylabrobot` -> `https://github.com/PyLabRobot/pylabrobot.git`.
- `git ls-tree HEAD external/pylabrobot`: gitlink `786ac2c4e4f7afe37885af2d98ff5b0afe274c67` (mode 160000). Same at `origin/main`.
- The submodule directory in this worktree is **empty** (`ls -la external/pylabrobot` shows only `.` and `..`). Nothing PLR-side is readable from the worktree itself.
- **Superseded by section 5.** As first written, the commit object `786ac2c4e` was reported absent from `~/projects/pylabrobot` and `~/repos/pylabrobot`. That was wrong or has since changed: `git -C ~/projects/pylabrobot cat-file -t 786ac2c4e` now prints `commit`, and the sprint's #7165 worktree has the pin checked out (`external/pylabrobot` HEAD `786ac2c4e4f7afe37885af2d98ff5b0afe274c67`).
- Version of the pin: in-tree notes state `786ac2c4e` is PLR **1.0.0b1** (`coxswain/src/coxswain/plr/param_namespace.py:18`, `scripts/spikes/261014_plr_tip_dispense_residue_repro.bth.toml:6`). **Superseded by section 5:** `pylabrobot/version.txt` was read at the pin and is `1.0.0b1`.
- Trees read in this task:
  - **T1** `~/projects/pylabrobot`, HEAD `29e97af50685a671c47ba6972937d1f485cb3020` (commit dated 2026-11-17), `pylabrobot/version.txt` = `1.0.0b1`. **Not** proven equal to the pin.
  - `~/repos/pylabrobot` HEAD `03a0e784`, version `0.2.2`. Not used for any verdict (older 1.0-dev lineage per plan; not the pin).

### Which PLR each import path targets (REPL and praxis)

- `pylabrobot.legacy.*` is the 1.0 home of the pre-1.0 liquid-handler and frontend/backend stack. Counts of `pylabrobot.legacy` mentions in praxis, web-repl and scripts (rg, code files):
  - `praxis/backend/core/simulation/chatterbox_runner.py`: 20
  - `praxis/backend/services/hardware_discovery.py`: 10
  - `scripts/generate_browser_db.py`: 18
  - `web-repl/scripts/gen_viz_fixtures.py`: 3
  - `praxis/protocol/protocols/{plate_preparation,serial_dilution,selective_transfer,kinetic_assay,simple_transfer}.py`: 1 each; `praxis/protocols/hello_world.py`: 1
  - `web-repl/overlay/assets/python/web_bridge.py` names `pylabrobot.legacy` in comments and a `_PLR_LEGACY_PACKAGES` mapper (lines ~175-224), i.e. it rewrites pre-1.0 FQNs to legacy twins.
- `pylabrobot.resources.*` (1.0 resource surface) is what the REPL overlay imports: `web-repl/overlay/assets/python/web_bridge.py` (25 hits, e.g. :153 `from pylabrobot.resources import Deck`), `web-repl/overlay/assets/python/praxis/display/context.py` (5), `praxis/display/deck.py` (2), `web-repl/bootstrap/praxis_bootstrap.py:194` (spray of `pylabrobot.resources` onto builtins).
- REPL wheel source: `web-repl/scripts/build_wheels.py:6-7` exports `pylabrobot-<version>+g<sha8>` via `git archive` from `external/pylabrobot` **at its pinned SHA**. So the REPL wheel tracks the gitlink (786ac2c4e), not a separate version.
- Root `pyproject.toml:42` declares `pylabrobot = { path = "external/pylabrobot", editable = true }`, so praxis tests import the submodule tree.
- Stale vendored visualizer: `web-repl/overlay/assets/visualizer/lib.js` (VENDOR_MANIFEST) per plan is PLR 0.2.2; not re-verified in this pass.

## 2. Rename table

Status rule: `verified` = new name read as a definition in a named PLR tree at a stated commit/version with file:line. Everything not read is `unverified`. **This section's `verified` rows were read in T1 only; section 5 re-verifies them against the pin itself and supersedes this section wherever the two differ.** T1 is demonstrably not the pin (the carrier factories sit one line lower in T1: `tip_carriers.py:265`, `plate_carriers.py:106` in T1 against `:264`, `:105` at the pin).

Verified tree for all `verified` rows below: **T1** (`~/projects/pylabrobot` @ `29e97af5`, version 1.0.0b1). That is not the pin `786ac2c4e`.

Usage columns are rg hits in THIS tree (worktree), code files only; JSON, ipynb, minified JS, `out/` dirs, spikes and `external/` excluded (spikes already use the new names; see row notes). The grep is reproducible with `rg -n "<old name>" --glob '!**/*.json' --glob '!**/*.ipynb' --glob '!**/*.js' --glob '!**/out/**' --glob '!external/**'`.

| # | old name | new name | where used in THIS tree (file:line) | status | evidence (tree, file:line) |
|---|---|---|---|---|---|
| R1 | `TIP_CAR_480_A00` | `hamilton_tip_carrier_L5` | Code: `praxis/backend/core/simulation/chatterbox_runner.py:35` (import), `:381` (call). `web-repl/scripts/gen_viz_fixtures.py:172,192`. `web-repl/design/notebook-display/index.html:35,43`. `web-repl/tests/test_display_labware.py:394` (a list of deprecated names the test guards against; not an API call). | verified | T1: def `pylabrobot/resources/hamilton/tip_carriers.py:265` (`def hamilton_tip_carrier_L5(name: str) -> TipCarrier`); deprecated alias `tip_carriers.py:379-382` warns "Use 'hamilton_tip_carrier_L5' instead". New name already used in `scripts/spikes/261014_plr_tip_dispense_residue_repro.py:79`. |
| R2 | `PLT_CAR_L5AC_A00` | `hamilton_plate_carrier_L5_ac` | Code: `chatterbox_runner.py:34` (import), `:362`, `:388` (calls), `:407` (comment). `web-repl/scripts/gen_viz_fixtures.py:171,196`. `web-repl/design/notebook-display/index.html:35,47`. `web-repl/overlay/assets/python/web_bridge.py:290` (comment "from PLT_CAR_L5AC_A00"), `:400` (comment/docstring context, not inspected further). `scripts/generate_browser_db.py:931` (comment). Generated/data: `praxis/web-client/src/assets/browser-data/resources.ts:80` (display string). Vocabulary, NOT API: `coxswain/tests/test_categorize.py:38,55`, `test_clarify_matcher.py:56,163`, `test_fft_gate.py:256,264`. | verified | T1: def `pylabrobot/resources/hamilton/plate_carriers.py:106` (`def hamilton_plate_carrier_L5_ac(name: str) -> PlateCarrier`); deprecated alias `plate_carriers.py:752-755` warns "Use 'hamilton_plate_carrier_L5_ac' instead". New name used in `scripts/spikes/261014_plr_96head_residue_repro_latest.py:49,72`. |
| R3 | `Cor_96_wellplate_360ul_Fb` | `cor_96_wellplate_360uL_Fb` | Code: `praxis/backend/core/simulation/chatterbox_runner.py:37,260,344,663`. `praxis/backend/core/deck_config.py:33`. `praxis/backend/services/resource_type_definition.py:89,110` (docstrings). `praxis/backend/services/resource_type_validation.py:253,271` (docstrings). `praxis/backend/utils/plr_static_analysis/parser.py:212`. `praxis/backend/utils/plr_static_analysis/visitors/resource_factory.py:7`. `web-repl/overlay/assets/python/web_bridge.py:272,290`. `web-repl/scripts/gen_viz_fixtures.py:173,197`. `web-repl/design/notebook-display/index.html:37,48,49`. `web-repl/tests/test_display_labware.py:394,414` (guard list). `scripts/survey_plr_deprecations.py:7`. FQN-string fixtures (these are DB-facing strings; see plan section 2D/4): `tests/backend/core/test_deck_config.py:20`, `tests/backend/core/test_consumable_assignment.py:76,104`. Training: `training/floor_gen/exec_verify.py:55`, `training/overlay_gen/exec_verify.py:57`. | verified | T1: def `pylabrobot/resources/corning/plates.py:34` (`def cor_96_wellplate_360uL_Fb(name: str, with_lid: bool = False) -> Plate`); deprecated alias `plates.py:191-198` (`def Cor_96_wellplate_360ul_Fb`, "Use `cor_96_wellplate_360uL_Fb()` instead"). New name already used in `scripts/spikes/261014_plr_tip_dispense_residue_repro.py:42,83`. |
| R4 | `rails=` (kwarg of `assign_child_resource`) | `track=` | Code: `praxis/backend/core/simulation/chatterbox_runner.py:363,384,389,404,413`. `scripts/repl_smoke.py:654`. `training/verify/deck.py:482,494,539` (plus `:13,14,51` docstrings/imports). `training/tests/test_deck_lidded_tip_racks.py:200`. `training/verify/tests/test_build_setup.py:9,58`. `web-repl/overlay/assets/python/web_bridge.py:421` (`rails=entry["rails"]`; the manifest key `"rails"` is data, keep it, map at the call site). `web-repl/scripts/gen_viz_fixtures.py:194,198`. `web-repl/design/notebook-display/index.html:45,50`. `web-repl/tests/test_browser_visualizer.py:330,386`. `web-repl/tests/test_repl_smoke_resume.py:1670`. | verified (name/kwarg only; see R4b) | T1: `pylabrobot/resources/hamilton/hamilton_decks.py:530-536` signature has `track: Optional[int]` (:535) and `rails: Optional[int]` (:536); `:559` "rails: Deprecated, use `track`"; `:571` "`rails=` keeps the bounds it had". Spikes already use `track=` (`scripts/spikes/261014_plr_tip_dispense_residue_repro.py:81,85`). |
| R4b | `rails=N` value -> `track=N` value (same integer) | (same) | same sites as R4 | unverified | Not shown equal. `hamilton_decks.py:229-230` says STAR decks' old rail count was "two more" than tracks (`star_decks.py:55`), and `:571` says `rails=` kept its old bounds. A numeric `rails=21` may not mean `track=21`. Needs a probe per deck class before any value is rewritten. |
| R5 | `num_rails` (deck attribute / kwarg) | `num_tracks` | Python code: `web-repl/overlay/assets/python/praxis/viz/browser.py:41,53-77,206-207` (shim that DERIVES `num_rails = num_tracks + offset` for the vendored renderer). `web-repl/overlay/assets/python/praxis/display/deck.py:41`. `web-repl/scripts/gen_viz_fixtures.py:80,83,117,136,217,222`. `web-repl/tests/test_browser_visualizer.py:410-467` (many). `scripts/plr10/phase2_inventory.py:62,73` (mapping table). TypeScript readers: 13 `num_rails` hits under `praxis/web-client/src` (counted, not each line-checked; plan section 2C lists them). Vendored `web-repl/overlay/assets/visualizer/lib.js` reads `num_rails` (not hand-edited). | verified | T1: `pylabrobot/resources/hamilton/hamilton_decks.py:177` (`self.num_tracks = _resolve_num_tracks(...)`); `:107-133` `_resolve_num_tracks` (raises if both given); `:234-237` `num_rails` is a deprecated property ("use `num_tracks`"). `star_decks.py:34` `num_tracks` parameter; `:55` says num_rails "counted two more than num_tracks". |
| R6 | `Cor_96_wellplate_360ul_Fb_Lid` | `cor_96_wellplate_360uL_Fb_lid` | No hits in praxis/web-repl/training/scripts code for `Fb_Lid` (rg, code files). Plan's `plates.py:213` location confirmed as a warning. | verified | T1: def `pylabrobot/resources/corning/plates.py:83` (`def cor_96_wellplate_360uL_Fb_lid`); deprecated text `plates.py:213-214` "Use cor_96_wellplate_360uL_Fb_lid() instead". |
| R7 | `hamilton_1_trough_200ml_Vb` | `hamilton_1_trough_200mL_Vb` | `praxis/backend/core/simulation/chatterbox_runner.py:42` (import), `:262` (`"Trough": lambda name: hamilton_1_trough_200ml_Vb(name=name)`). `scripts/survey_plr_deprecations.py:7` (docstring). | verified | T1: def `pylabrobot/resources/hamilton/troughs.py:138` (`def hamilton_1_trough_200mL_Vb`); old alias `troughs.py:182-189` says "will be removed after 2026-07" (today is 2026-12-09, so the stated removal date has passed in T1, but the alias still exists in T1). |
| R8 | `rails_for_x_coordinate` / `rails_to_location` | `track_for_x_coordinate` / `track_to_location` | No praxis-code call sites of the old names found. `scripts/plr10/phase2_inventory.py:64,65,73` (inventory mapping). New names already used: `web-repl/overlay/assets/python/praxis/display/deck.py:138`, `web-repl/tests/test_display_deck.py:542,623,624`. | verified | T1: `pylabrobot/resources/hamilton/hamilton_decks.py:77` (`def track_for_x_coordinate`), `:89-90` (`rails_for_x_coordinate`, "Deprecated. Use `track_for_x_coordinate`"), `:199` (`track_to_location`), `:212` (`rails_to_location`). |

**Tally: 9 rows (R1-R8 plus sub-row R4b). verified 8 (R1-R8, all in T1 @ 29e97af5; re-verified against the pin in section 5), unverified 1 (R4b, resolved as "not equal" in section 5), contradicted 0.** R4b is the value-semantics question for R4.

Not in the requested table but found in this tree and not verified as renames: `total_tip_length` (praxis `resource_type_validation.py:335` no longer uses it; see section 3).

## 3. Plan assumptions re-probed

Plan = `~/projects/praxis/.praxia/docs/plans/261209_plr1-migration-phase2.md` (main checkout, untracked). The plan's `:line` cites were written against the pre-#184 branch and have drifted.

| # | plan assumption | re-probe result | status | evidence |
|---|---|---|---|---|
| A1 | Pin is 0.2.2 (`external/pylabrobot/pylabrobot/version.txt` = 0.2.2). | Pin is gitlink `786ac2c4e`, which in-tree notes call 1.0.0b1. The submodule is empty in this worktree, so version.txt was not read here; section 5 read it at the pin: 1.0.0b1. | contradicted | `git ls-tree HEAD external/pylabrobot`; `coxswain/src/coxswain/plr/param_namespace.py:18`. |
| A2 | Zero `pylabrobot.legacy` imports in praxis code (one docstring hit). | False on this tree: `chatterbox_runner.py` 20, `hardware_discovery.py` 10, `generate_browser_db.py` 18, plus protocol modules. | contradicted | rg counts in section 1. |
| A3 | `resource_type_validation.py:335` uses `getattr(tip,"total_tip_length",None)` (silent None bug). | On this HEAD line 335 is `getattr(tip, "size_z", None)` with a "PLR 1.0: ... size_z is the tip length" comment. The bug is already fixed here. `total_tip_length` is absent from T1 python (only in `pylabrobot/visualizer3D/static/format.js:43`). | contradicted (already fixed on this tree) | `praxis/backend/services/resource_type_validation.py:335-336`; T1 rg `total_tip_length` (no `.py` hits); `pylabrobot/resources/tip.py:15,27` has `size_z`. |
| A4 | `does_tip_tracking` import sites `training/verify/verifier.py:239`, `training/tests/test_verify_postconditions.py:79`. | Sites exist; verifier line drifted to `:300-301`; test at `:79,85` as stated. T1 defines `does_tip_tracking` in `pylabrobot/resources/tip_tracking.py:12` (not `tip_tracker.py`). Whether the praxis import path is a deprecated shim was not established. | unverified (line drift confirmed) | rg above; T1 `pylabrobot/resources/tip_tracking.py:8,12`; `pylabrobot/resources/tip_tracker.py` exists but its shim body was not read. |
| A5 | Plan's `plr_deprecations.json` has no carrier deprecations (stale). | Not re-run in this pass. | unverified | `training/verify/data/plr_deprecations.json` not inspected. |
| A6 | Plan's rename targets (TIP_CAR, PLT_CAR, Cor_96, trough, rails, num_rails, rails_to_location, Lid). | Confirmed in T1 (section 2). The plan's cited lines match T1 for the factory defs (`tip_carriers.py:265`, `plate_carriers.py:106`, `plates.py:34`) and for `hamilton_decks.py:530-577,107-133,177`. At the pin the carrier factories are one line earlier (`tip_carriers.py:264`, `plate_carriers.py:105`), which shows T1 is not the pin. | verified (in T1; the names are re-verified at the pin in section 5) | Sections 2 and 5. |
| A7 | `web_bridge.py:350` `rails=entry["rails"]` is manifest-driven. | Now `web-repl/overlay/assets/python/web_bridge.py:421`. Line drifted; the data-driven form is still present. | verified (line drift) | `web_bridge.py:421`. |
| A8 | `Cor_96_wellplate_360ul_Fb` is referenced in `resource_type_definition.py:89,110`, `resource_type_validation.py:253,271`. | Confirmed (docstring-only references). | verified | rg in section 2, R3. |
| A9 | Spike/REPL code already on 1.0 names. | Partly true: `scripts/spikes/261014_*` and `web-repl/design/notebook-display/make_fixture.py:58,63` use `track=` and new factory names; `chatterbox_runner.py` and `gen_viz_fixtures.py` still use old names. Mixed state. | verified | rg; see R1-R5 usage. |
| A10 | Shim `pylabrobot.resources.tip_tracker.TipTracker` -> `pylabrobot.legacy.tip_tracker.TipTracker` (plan section 1). | T1 has `pylabrobot/legacy/tip_tracker.py:30` (`class TipTracker`). The `resources/tip_tracker.py` shim body was not read. | unverified (legacy class verified; shim body not read) | `pylabrobot/legacy/tip_tracker.py:30`. |
| A11 | Plan's removal-date urgency (trough alias "after 2026-07"). | Date text is in T1 (`troughs.py:182-189`); alias still present in T1. Section 5 confirms the pin carries it (`troughs.py:182`, `# remove 2026-07`), and that the Corning shims are marked `# remove v1b1` (`plates.py:191,206`). | verified at the pin (section 5) | R7. |
| A12 | Vendored visualizer `lib.js` reads `num_rails` and is PLR 0.2.2. | `lib.js` not inspected; `praxis/viz/browser.py:41-77` documents that the renderer reads `num_rails`, which is consistent. | unverified (version stamp) | `web-repl/overlay/assets/python/praxis/viz/browser.py:41-56`. |

## 4. Open items for W1-W3

- R4b must be probed per deck class (STAR vs Vantage/Nimbus) before any `rails=` value is rewritten to `track=`.
- Pin equality: **done in section 5** (the pin was readable in the #7165 worktree). Rows are verified at the pin there; sections 2 and 3 keep their T1 evidence as first written.
- TS readers of `num_rails` (13 hits in `praxis/web-client/src`) were counted, not line-checked.

## 5. Addendum: re-verified against the pin (orchestrator, same sprint)

The fixer could not read the pin, so section 2 was checked against T1 only. The pin source is readable in the sprint's #7165 worktree (`external/pylabrobot`, `git rev-parse HEAD` = `786ac2c4e4f7afe37885af2d98ff5b0afe274c67`, `pylabrobot/version.txt` = `1.0.0b1`). Definitions below were read there (paths relative to `pylabrobot/` in that tree).

| Row | New name defined at the pin | Old name at the pin |
|---|---|---|
| R1 | `hamilton_tip_carrier_L5` (`resources/hamilton/tip_carriers.py:264`) | `TIP_CAR_480_A00` still defined (`tip_carriers.py:374`), a deprecated alias; also imported by pin tests (`hamilton/star/driver/simulator_head96_tests.py:11`) |
| R2 | `hamilton_plate_carrier_L5_ac` (`resources/hamilton/plate_carriers.py:105`) | `PLT_CAR_L5AC_A00` still defined (`plate_carriers.py:700`), a deprecated alias; also used by pin tests (`hamilton/star/driver/features/autoload_tests.py:13,175`) |
| R3 | `cor_96_wellplate_360uL_Fb` (`resources/corning/plates.py:34`) | `Cor_96_wellplate_360ul_Fb` still defined (`plates.py:191`), marked `# remove v1b1` |
| R6 | `cor_96_wellplate_360uL_Fb_lid` (`plates.py:83`) | `Cor_96_wellplate_360ul_Fb_Lid` still defined (`plates.py:206`), marked `# remove v1b1` |
| R7 | `hamilton_1_trough_200mL_Vb` (`resources/hamilton/troughs.py:138`) | `hamilton_1_trough_200ml_Vb` still defined, marked `# remove 2026-07` (`troughs.py:182`) |
| R8 | `track_for_x_coordinate` (`hamilton_decks.py:77`), `track_to_location` (`hamilton_decks.py:199`) | `rails_for_x_coordinate` (`:89`) and `rails_to_location` (`:212`) are deprecated shims that warn |
| R5 | `num_tracks` (`hamilton_decks.py:107-133`, `_resolve_num_tracks`) | `num_rails` accepted with a DeprecationWarning; passing both raises `ValueError` |

Result: every row R1-R8 is now **verified at the pin**. R4 (`rails=` -> `track=`) is evidenced by the placement method at the pin: it raises `ValueError("pass track, not both track and rails")` when both are given (`hamilton_decks.py:574`) and emits a DeprecationWarning for `rails` (`:575-578`). Only R4b (value semantics) differs, below.

R4b is resolved as **not equal**: `hamilton_decks.py` states "STAR decks counted two more rails than they have tracks, which is what `num_rails` said and what `rails=` placement was bounded by" and keeps `_rails_beyond_tracks` for the deprecated names only (base value 0 at `hamilton_decks.py:231`; STAR sets 2 at `star_decks.py:26`). A numeric `rails=N` must not be rewritten to `track=N` blindly; convert per deck type.

Consequence for the plan: because the old names are deprecated shims at the pin, the W1-W3 rename slices are not forced by an import break. They are forced by the shim removal markers, and both kinds are already due: the Corning shims are marked `# remove v1b1` (`plates.py:176,191,206`) and the trough shims `# remove 2026-07` (`troughs.py:167,182,197`). Re-inventory the markers per shim before scheduling W1; this is the stronger reason to schedule the renames soon.
