---
title: PLR 1.0 migration phase 2 plan (backlog 5664)
description: 'Decomposed plan for moving praxis off the deprecated PLR 1.0 resource surface: replacement map, DB class-path migration design, workstreams W0-W6, risks. Written against a pre-#184 branch; re-inventory on main first.'
status: draft
task_id: 261209_plr1-repl-fixes
date: '261209'
sprint: ''
backlog_ids: ''
---

# Plan: PLR 1.0 migration phase 2 (backlog #5664), task 261209_plr1-repl-fixes


## 0. Provenance and caveats (read first)
- Branch design/notebook-display is PRE-#184. external/pylabrobot/pylabrobot/version.txt = 0.2.2; no legacy/ dir; zero `pylabrobot.legacy` imports in praxis code (one docstring hit, web-repl/scripts/gen_viz_fixtures.py:10). All praxis file:line cites below are at THIS branch, not origin/main (f78c4bf2). Re-inventory on main before starting. [verified]
- 1.0.0b1 source used for replacement names: ~/projects/pylabrobot (version.txt = 1.0.0b1) [verified]. Not proven equal to the pin 786ac2c4e (not in any local object DB). ~/repos/pylabrobot is an older 1.0-dev (lacks the carrier renames, pre-tracks): do not use.
- training/verify/data/plr_deprecations.json is stamped dd79c4c89 / 0.2.2: it has NO carrier deprecations. Stale for this work. [verified]

## 1. Replacement map (verified against ~/projects/pylabrobot/pylabrobot/resources)
| Deprecated | 1.0 name | Evidence |
|---|---|---|
| TIP_CAR_480_A00 | hamilton_tip_carrier_L5 | hamilton/tip_carriers.py:379-382 (warn text), def :265 |
| PLT_CAR_L5AC_A00 | hamilton_plate_carrier_L5_ac | hamilton/plate_carriers.py:752-755, def :106 |
| Cor_96_wellplate_360ul_Fb | cor_96_wellplate_360uL_Fb | corning/plates.py:191-198, def :34 (note uL case) |
| Cor_96_wellplate_360ul_Fb_Lid | cor_96_wellplate_360uL_Fb_lid | plates.py:213 / ~:82 |
| hamilton_1_trough_200ml_Vb | hamilton_1_trough_200mL_Vb | hamilton/troughs.py:182-189, def :138 (removal "after 2026-07": already past) |
| assign_child_resource(x, rails=N) | assign_child_resource(x, track=N) (singular kwarg) | hamilton_decks.py:530-577 |
| deck.num_rails | deck.num_tracks | hamilton_decks.py:107-133,177 |
| rails_for_x_coordinate / rails_to_location | track_for_x_coordinate / track_to_location | :77-89, :199-212 |
| pylabrobot.resources.tip_tracker.TipTracker (shim) | pylabrobot.legacy.tip_tracker.TipTracker | resources/tip_tracker.py:22; legacy/tip_tracker.py exists |
| LiquidHandler | pylabrobot.legacy.liquid_handling.liquid_handler | exists in fork |
Other deprecated plate/tube/trough/tip-rack factories (~100 in corning/celltreat/cellvis/agenbio/hamilton tip_racks etc.): do NOT hand-write; W0 generates the full map.
- Tip.total_tip_length is GONE in 1.0 (no match in resources/tip.py). praxis/backend/services/resource_type_validation.py:335 `getattr(tip,"total_tip_length",None)` therefore silently returns None. Real latent bug; item text says "already done" but not on this branch. Fix = size_z (verify attr at pin). [verified absence; replacement unverified]
- "TipTracker deprecated": praxis code has no runtime TipTracker import (only comments: core/state_transform.py:9; plr-sema docstrings). The live uses are `pylabrobot.resources.tip_tracker import does_tip_tracking`: training/verify/verifier.py:239, training/tests/test_verify_postconditions.py:79. `set_tip_tracking/does_tip_tracking` are exported from pylabrobot.resources/__init__.py:67-70 (not deprecated). Workstream 3 is therefore tiny; confirm the does_tip_tracking import is the shim (unverified).

## 2. Inventory (praxis-owned only; excludes external/, node_modules, .praxia, plr-sema/data/*.json, training/verify/data/*.json which are regenerated, not migrated)
A. Deprecated factories (bucket: call sites)
- praxis/backend/core/simulation/chatterbox_runner.py: imports :33-42, uses :257,259,341,359,378,385,660 (~12). Also hard-coded rails=N at :360,381,386,401,410.
- web-repl/scripts/gen_viz_fixtures.py :138-165; web-repl/design/notebook-display/make_fixture.py :27-55 (+ index.html:45,50); web-repl docs in web_bridge.py:201,219,329 (comments/docstrings).
- Docs/strings only: praxis/backend/core/deck_config.py:33, services/resource_type_definition.py:89,110, resource_type_validation.py:253,271, plr_static_analysis/parser.py:207, visitors/resource_factory.py:7, scripts/survey_plr_deprecations.py:7,36.
- FQN-string fixtures (tests): tests/backend/core/test_consumable_assignment.py:76,104; tests/backend/core/test_deck_config.py:20,25 (the 'ver' one is a deliberately bogus module); tests/models/test_domain/test_resource_definition.py:47; test_well_data_output.py:102,109 (fake modules; leave).
- Vocabulary, NOT API (leave): coxswain/tests PLT_CAR_L5AC_A00 and "rails 7" position strings (test_categorize.py:38, test_clarify_matcher.py:56, test_fft_gate.py:256). Decide explicitly in W1: coxswain kernel instance names mirror Hamilton hardware names; they are a corpus/UX decision, not a PLR import.
- training/verify/deck.py:13-14,51,427-484 (DeckFactory builds TIP_CAR/PLT_CAR, rails=21,rails=1/9): check whether it imports factories by name (unverified; the 6 hits include docstrings).
B. rails= -> track= (code)
- chatterbox_runner.py:360,381,386,401,410 (5)
- scripts/repl_smoke.py:452 (1); training/verify/deck.py:484 (1)
- web-repl/tests/test_browser_visualizer.py:330,386 (2); gen_viz_fixtures.py:161,165 (2); make_fixture.py:50,55 + index.html:45,50 (4)
- web-repl/overlay/assets/python/web_bridge.py:350 `rails=entry["rails"]` -- DATA-DRIVEN from layout manifests (key "rails"). Changing kwarg is easy; renaming the manifest key is a contract change: keep key, map at the call site.
C. Wire-format consumers of num_rails (RISK, not "migration")
- deck.serialize() now emits num_tracks, drops rotation/barcode (premises doc 260929...plr10-premises.md:73-77, secondhand). Readers of num_rails: praxis/web-client .../deck-view.component.ts:27,816-825; deck-catalog.service.ts:624,741; deck-generator.service.ts:206,277; wizard-state.service.ts:159; plr.models.ts:23; mock-deck-data.ts:33; specs deck-catalog.service.spec.ts:266, deck-generator.service.spec.ts:88,116; vendored 2D visualizer web-repl/overlay/assets/visualizer/lib.js:929,1363-1471,1522,4963 (VENDOR_MANIFEST says PLR 0.2.2). Rule: accept both (num_tracks ?? num_rails) in readers first; never flip emitters before readers.
D. Tips-as-resources: see section 1 (resource_type_validation.py:335; does_tip_tracking shim imports x2).
E. Stored class paths (see section 4). Browser-side seeds: praxis/web-client/src/assets/browser-data/plr-definitions.ts (95 fqn), resources.ts (11), plr-resource-definitions.json (5); scripts/generate_browser_db.py (fqn constants :171,282-311,368-369,664-679,790-795; 15 pylabrobot refs). Generated artifacts: regenerate, never hand-edit.
F. Code that WALKS/assumes module paths (affected by the legacy move, phase-1 residue): services/hardware_discovery.py:74-210 (plr_backend strings), utils/plr_inspection/runtime.py (29 refs: "pylabrobot.liquid_handling.resources|backends|machines" at :208,231,242,271,301...), utils/plr_static_analysis/models.py:480-483 (BACKEND_TYPE_TO_FRONTEND_FQN) and manufacturer_inference.py VENDOR_MODULE_PATTERNS:44, services/resource_type_definition.py:39,119 (pkgutil.walk_packages over `pylabrobot` also walks pylabrobot.legacy.*), commons/overrides.py:31-37. These decide what FQNs get WRITTEN to the DB, so they must be fixed before/with the DB migration.

## 3. Ordering / dependencies
W0 (pin + map + probe) -> W1,W2,W3 (independent, parallel) -> W4 (alias resolver) -> W5 (DB migration; needs W0 map and W4) -> W6 (regen artifacts; needs W1-W3 done). Related items to link (titles seen via store search; bodies unread): #5622 plr-sema TipTracker 1.0, debt #1291 web_bridge top-level namespace imports, #6593 browser REPL on 1.0.0b1 before shim inventory, #5672. W1-W3 touch chatterbox_runner.py/web_bridge.py: serialize or expect merge friction. Rebase on origin/main first (design branch is behind; spec 260929 line 4468 notes it).

## 4. DB class-path migration design
Columns holding PLR paths (alembic baseline 8bb1b518a5ae_v0_1_alpha_baseline.py): deck_definition_catalog.fqn :32 (unique ix :55) + compatible_resource_fqns JSON :318; decks.fqn :64; machines.fqn :112; resource_definitions.fqn :186 (UNIQUE ix :217); resources.fqn :232; workcells.fqn :288; function_protocol_definitions.fqn :336 + deck_construction_function_fqn :347; machine_frontend_definitions.fqn :397 (unique); machine_backend_definitions.fqn :422 (unique); parameter_definitions.fqn :446; protocol_asset_requirements.fqn :476 + type_hint_str/actual_type_str (models/domain/protocol.py:221-223); machine_definitions.fqn :567 (unique) + frontend_fqn :576 + available_simulation_backends JSON (machine_type_definition.py:118,125). Also JSON blobs: properties_json, plr_state, constraints_json, location_constraints_json (may embed class paths; unverified, scan first).
Which actually change: (a) machine/frontend/backend/LH paths pre-legacy -> pylabrobot.legacy.* (phase-1 residue, hardware_discovery.py, models.py:480); (b) resource_definitions/resources/asset-requirement FQNs of renamed factories (pylabrobot.resources.corning.plates.Cor_96_wellplate_360ul_Fb -> ...cor_96_wellplate_360uL_Fb). Plain module-level re-export aliases (pylabrobot.resources.Plate) do NOT change.
Vehicle: UNVERIFIED. Only a baseline alembic revision exists; db.py:268 uses Base.metadata.create_all; I found no `alembic upgrade` call in praxis/, scripts/, or CI. First step of W5 = determine how real deployments evolve schema. A data-only alembic revision (new file; PG JSONB + SQLite lite mode both) is preferred if alembic is used; otherwise a one-shot idempotent CLI (scripts/migrate_plr_fqns.py) run by operators, with --dry-run default.
Algorithm (idempotent, from a JSON rename map generated in W0, never hand-written; map is a function old->new, closed under repeated application, new names never appear as keys):
 1. Dry-run report: per table/column, count of rows matching a key; count of collisions.
 2. Audit table plr_fqn_migration_audit(run_id, table, pk, column, old_value, new_value, ts) written in the same transaction as the update.
 3. Non-unique columns: UPDATE ... SET fqn=new WHERE fqn=old (re-run is a no-op).
 4. Unique-fqn tables (resource_definitions, machine_definitions, backend/frontend defs, deck_definition_catalog): discovery upserts by fqn (resource_type_definition.py:234-263) so a new-fqn row may ALREADY exist beside the old one. If target exists: MERGE (repoint referrers, delete old row, audit both); else in-place UPDATE. Whether referrers use FK id or fqn string is unverified: check first (this decides merge complexity).
 5. JSON columns: structural rewrite of strings equal to a key (exact match, not substring), PG and SQLite via python-side load/dump in batches.
 6. Rollback: replay audit table backward by run_id (old_value restore; for merged-away rows the audit stores the full row JSON). Do NOT rely on a reverse map (ambiguous after merges). Requires DB backup before run for production.
Second population outside "server DB": browser OPFS SQLite seeded from generated browser-data; handled by regenerating seeds (W6) plus the alias resolver; existing user OPFS DBs are only protected by the resolver (W4).
Read-time alias resolver (W4): one shared helper `resolve_plr_fqn(fqn)->fqn` used at every importlib site: asset_manager/resource_manager.py:268, machine_manager.py:53, core.py:109, location_handler.py:66, core/deck_config.py:121 (_import_class), workcell_runtime/utils.py:25, simulation/chatterbox_runner.py:134, web_bridge.py _import_class (:238), services/introspection.py:28. Emits a one-time warning log per alias so unmigrated rows are visible. Mapping loaded from the same JSON as W5.

## 5. Work items (small, each with a done-signal)
W0 Pin + map + probe (S). Check out/gets pin in submodule on main; regenerate training/verify/data/plr_deprecations.json (scripts/survey_plr_deprecations.py); derive plr_fqn_renames.json from "Use X instead" messages + shim modules; ALSO add runtime import probe with warnings->errors because the AST survey only catches warnings.warn inside function bodies (misses module __getattr__ shims such as resources/tip_tracker.py:22). Done: `uv run pytest tests/utils/test_plr_rename_map.py -q` passes; every map value importable at the pin; no map key equals a value.
W1 Factories (M). chatterbox_runner.py, gen_viz_fixtures.py, make_fixture.py(+index.html), docs/docstrings; sim lambdas at chatterbox_runner.py:257-259; coxswain decision recorded. Done: new test `tests/backend/core/test_no_deprecated_plr.py` imports chatterbox_runner under `-W error::DeprecationWarning` and builds deck: green; allowlisted grep-gate `rg -n "TIP_CAR_480_A00|PLT_CAR_L5AC_A00|Cor_96_wellplate_360ul_Fb|hamilton_1_trough_200ml_Vb" praxis web-repl/scripts web-repl/design scripts` returns only allowlisted docs lines.
W2 rails->track (M). 5 code sites + web_bridge:350 mapping + readers accept num_tracks ?? num_rails (TS + lib.js decision: vendored lib.js regenerated by vendor script, do not hand-edit). Done: `bun test`/vitest on deck-view, deck-catalog, deck-generator specs (single files) pass with both num_tracks and num_rails fixtures; `uv run pytest web-repl/tests/test_browser_visualizer.py -k tip_tracking` passes under -W error::DeprecationWarning (CI for Pyodide).
W3 Tips (S). resource_type_validation.py:335 -> size_z with a test that asserts non-None; verifier.py:239 / test_verify_postconditions.py:79 import does_tip_tracking from pylabrobot.resources. Done: `uv run pytest tests -k tip_length` red-then-green; `rg "resources.tip_tracker" praxis training` empty.
W4 Alias resolver + discovery path fixes (M). Done: unit test feeds old FQNs (pre-legacy machine path, Cor_96_wellplate_360ul_Fb) to each importlib site and gets live classes with exactly one warning; phase-1 residue strings in hardware_discovery.py, plr_inspection/runtime.py, models.py:480, walk_packages root fixed so a fresh discovery writes only 1.0 FQNs. Done signal: after `discover_and_synchronize_type_definitions` on empty sqlite, `SELECT count(*) FROM resource_definitions WHERE fqn IN (<map keys>)` = 0 (deprecated factories excluded from catalog or flagged).
W5 DB migration (L; plan-only first spike: vehicle + FK-vs-string referrers). Done: test on sqlite with seeded old rows: migrate, migrate again (0 changes), rollback restores bytes-equal rows; collision case (both old and new row exist) merged with referrers repointed; PG JSONB path covered by CI job if available (unverified).
W6 Regen artifacts (S). generate_browser_db.py + browser-data/*.ts/json, web-repl fixtures (FIXTURE_MANIFEST 0.2.2), fixture.js, vendored visualizer, plr-sema/data and training data (stamp changes). Done: generator rerun produces committed diff with no key from the map; manifests show 1.0.0b1; browser REPL smoke in CI only (repl.yml), no whole-suite local runs.

## 6. Test strategy
Narrow runs only (single file or -k; OMP/OPENBLAS threads capped); DeprecationWarning escalated to error for PLR imports; whole pytest/JAX suites go to CI/remote per local-compute-limits. Browser/Pyodide checks only in repl.yml. Each workstream owns one new test file named above. Do not reuse the 0.2.2 venv for PLR-touching tests: this checkout's venv has 0.2.2 (the pr-handoff used PYTHONPATH=/tmp/claude-1000/plr10 for 1.0), so tests must assert the tree is 1.0.0b1 first.

## 7. Risks
- Pin not local / names may differ from fork: W0 gate. (Mitigation: map generated from pin, importability test.)
- Wire format flip (num_rails -> num_tracks) breaks 2D visualizer/TS silently: readers first.
- Unique-index collision on resync: merge step (W5.4).
- Migration vehicle absent: W5 spike before any code.
- Unmigrated/OPFS rows: resolver is the safety net; do not remove until a release after migration.
- Removal date for hamilton_1_trough_*ml_Vb has passed (2026-07): W1 is urgent for that factory.
- Silent None from total_tip_length getattr: add assertion not None.
- web_bridge.py patches PlateHolder.__init__ (pedestal_size_z) :328-335; check still needed at pin (unverified).
Assumption tags: verified = read in ~/projects/pylabrobot or praxis at cited file:line; unverified = vehicle for DB migration, FK-vs-fqn referrers, training/verify/deck.py imports, JSON blob contents, does_tip_tracking shim status, equality of fork HEAD to pin 786ac2c4e, num_tracks wire format (secondhand from 260929 premises doc).
