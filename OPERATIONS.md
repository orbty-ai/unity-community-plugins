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

**Activation checklist: pending vendor pin.** Before the robots are turned on, land branch `align/mirror-8c14919` (commit `aa9f552`) through a **green** `workflow_dispatch` dry run of `catalog.yml` on that branch. Then fast-forward main, so that the catalog's four engine pins match the community mirror's current vendor: `8c149196b10a6acfb0040d069286f1c2f8c61bb8` (orbty-ai/unity `d104792a`) or whatever the mirror's main is at that time. Today main still pins `1b84a61`, because the validation run of that branch (F09) froze. Locally, `catalog.mjs` with `1b84a61` and with `8c149196` both reproduce main's generated files unchanged. That is not a substitute for a green run: nothing lands on main here without one.
