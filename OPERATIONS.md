# Operations

Operational notes for the community catalog workflow (`catalog.yml`). The intake, budgets and activation procedure live in [unity-community-mirror OPERATIONS.md](https://github.com/orbty-ai/unity-community-mirror/blob/main/OPERATIONS.md).

## Known failure mode: dispatched runs that never plan (observed 2026-12-05/06)

**Symptom.** A `workflow_dispatch` run is created and stays `queued` forever. It has **zero jobs**, and its run name is never resolved (it shows the workflow name, not `Intake <validation_id>` / `Catalog <validation_id>`). `gh run cancel` answers "Cannot cancel a workflow run that is completed". `POST /actions/runs/{id}/force-cancel` answers 409 "Cannot cancel a workflow run that has not been queued yet". The run never starts, writes nothing and holds no artifacts.

**Observed runs (still queued at 2026-12-06T02:57Z).**

| ID | REPOSITORY | RUN | REF | CREATED (UTC) |
|---|---|---|---|---|
| F01 | unity-community-plugins (`catalog.yml`) | 47545881229 | main | 2026-12-05T17:06:33Z |
| F02 | unity-community-plugins (`catalog.yml`) | 47595605083 | main | 2026-12-06T01:56:10Z |
| F03 | unity-community-mirror (`mirror.yml`) | 47536995643 | review/intake-complete | 2026-12-05T15:34:35Z |
| F04 | unity-community-mirror (`mirror.yml`) | 47537186068 | review/intake-complete | 2026-12-05T15:36:30Z |
| F05 | unity-community-mirror (`mirror.yml`) | 47543858518 | review/incremental-verification | 2026-12-05T16:45:33Z |
| F06 | unity-community-mirror (`mirror.yml`) | 47569365523 | fix/pr67-fixed-width-vendor | 2026-12-05T21:07:35Z |
| F07 | unity-community-mirror (`mirror.yml`) | 47586740689 | fix/pr70-legal-scope-review | 2026-12-06T00:15:05Z |
| F08 | unity-community-mirror (`mirror.yml`) | 47587014254 | fix/pr70-legal-scope-review | 2026-12-06T00:18:06Z |
| F09 | unity-community-plugins (`catalog.yml`) | 47615421827 | align/mirror-8c14919 | 2026-12-06T05:56:12Z |

Counts (2026-12-06T06:10Z): **3 in `unity-community-plugins`** (F01, F02, F09: 47545881229, 47595605083, 47615421827), 6 in `unity-community-mirror`. F09 is a branch dry run that froze while the workflow was enabled; the workflow was disabled after 10 minutes without jobs. F02 was dispatched with the workflow **enabled** and left enabled for an hour. It never started, and no scheduled run fired at 02:23 or 02:53 UTC during that hour. Some of the others were dispatched shortly before the workflow was disabled again. That is not a sufficient explanation: F02 froze while enabled, and the same enable-then-dispatch sequence passed 30 minutes earlier on a branch (run 47593066928).

**Ruled out.**
- *Concurrency.* Neither workflow has workflow-level `concurrency`. `catalog.yml` only has job-level groups (`community-catalog-writes` for publish/persist, `community-verification-<shard>` for verification); `mirror.yml` has none. A run with zero jobs never enters a job-level group.
- *A frozen run blocking later runs on the same ref.* F01 (main, 17:06:33Z) did not block main run 47546240868 (17:10:10Z), which completed successfully. Likewise, mirror main run 47545876235 (17:06:30Z) succeeded while other refs had frozen runs.

**Cause: not identified.** The repository configuration does not explain it. Do not delete frozen runs as a remedy: there is no evidence that they affect later runs.

**Detection.** A run of these workflows with no job **10 minutes** after creation is frozen (`gh api repos/<owner>/<repo>/actions/runs/<id>/jobs --jq .total_count` returns 0, `status` is `queued`). Generation and validation jobs have 5–20 minute timeouts, so a healthy run has jobs within a minute. Do not treat a frozen dispatch as a pass or as a failure of the code under test: dispatch a new run and record both ids.

**When the robots are turned on.** Enabling a workflow is not enough. For **each** workflow (`mirror.yml` in unity-community-mirror, `catalog.yml` here), confirm that the **first scheduled run actually starts (has jobs) and completes**. Until it does, the robots are **not** on: a schedule that only creates frozen runs silently stops intake, the catalog and revocation publishing. If the first scheduled run freezes, disable the workflow, record the run id here, and escalate to the owner.

**Activation checklist: pending vendor pin.** Branch `align/mirror-b0c6452` moves the catalog's four engine pins from `1b84a61` (vendor of orbty-ai/unity `85935057`) to the community mirror's main `b0c64527dd6600b0c4cd8efdd4b1406e4689d2f4` (vendor files equal to orbty-ai/unity main `e82298cb`, agnostic scripts). It supersedes `align/mirror-8c14919`. Locally, with both pins: `catalog.mjs` generation reproduces main's six generated files byte for byte (from `last-snapshot.json` and from the live mirror snapshot), `verification.test.mjs` passes 7/7 and the verification plan selects nothing (empty catalog). The new engine has a new verifier fingerprint, so the first run after activation plans a full installation review (zero entries today). That is not a substitute for a green run: it lands on main only after a **green** `workflow_dispatch` dry run of `catalog.yml` on that branch, which needs the workflow enabled (owner decision; dispatches into these repositories have frozen, see above).

Final review pin: all four engine references use 2088e9d2f12cec9c445d9c0af3b0fff66b30f211 (mirror PR #6, vendor of app 18636a09884ecc937a1e85c824254f50c2e30cb5, identity projection and deterministic adapter). This supersedes the b0c64527 activation target above. Owner authorized one temporary enable/dispatch dry_run=true/disable validation window; continuous operation remains disabled.

Earlier engine pin: all four engine references use f04e2b07656717ad89ea7256ef2cadbff22379f7 (mirror PR #14, vendor of app 2efec07ab7cb3f13baebfa17f83dd8a6a2a44f56; same vendor closure as unity-plugins main 85f4016d). This supersedes the 2088e9d2 pin above. Local simulation with both pins: `catalog.mjs` on the live mirror snapshot changes no generated file, `verification.test.mjs` passes 7/7, the verification plan is `full` with 0 entries and 0 shards; the verifier fingerprint changes (dd03a151… → e30dbad3…), so the first run after activation plans a full review of zero entries. No dispatched run on this pin yet; the workflow stays disabled.

Current engine pin: all four engine references use f54a377ab8de8289f2e6d5d6f55dcc8fa7c29808 (mirror PR #15), the commit the app's contracts workflow pins. This supersedes the f04e2b07 pin above. f04e2b07..f54a377a changes only the mirror's vendoring scripts (app-layout, vendor, check-vendor-drift); nothing under vendor/ and none of the scripts this workflow runs. Local simulation with both pins: `catalog.mjs` on the live mirror snapshot changes no generated file, `verification.test.mjs` passes 7/7, the verification plan is `full` with 0 entries and 0 shards, and the verifier fingerprint is unchanged (e30dbad3…). No dispatched run on this pin yet; the workflow stays disabled.

Current engine pin: all four engine references use 7b891879b4921578355924419c0aa45b34be9593 (mirror PR #16), the commit the app's contracts workflow pins after the S22 contract queue. This supersedes the f54a377a pin above. f54a377a..7b891879 changes only the mirror's vendoring (vendor.mjs resolves the app's workspace packages by their tracked sources and refuses closure files outside the recorded commit) and adds `sourceCondition` to scripts/identity.mjs; nothing under vendor/ changes. Because the verifier fingerprint covers scripts/identity.mjs it changes (e30dbad3… to e52c744b…), so the next catalog run starts a full verification instead of reusing records. No dispatched run on this pin yet; the workflow stays disabled.
