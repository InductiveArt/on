# on

Option 3: one runs table, kind-specific detail beside it.

Schema (rewrite, no migration: nothing is released yet, and v0.1.0 must ship with this shape so the upgrade scenario never has to carry two id spaces):
- runs: id (identity), kind (sync | pipeline | action | function), name, status, author, version, digest, parent_id -> runs.id (nullable), queued_at, started_at, finished_at.
- job_run_details: run_id -> runs.id, sync and pipeline specifics now in job_runs.
- action_edits: run_id -> runs.id, the edit ledger undo reads, now in the action ledger.
- Delete job_runs and the action ledger's own id sequence. One id space.

Behaviour:
- GET /runs?kind=&name= and GET /runs/{id} read runs only. One lookup, no kind branch.
- Queue: worker claims from runs where kind in (sync, pipeline) and status = queued, SKIP LOCKED, unchanged otherwise.
- Action and function runs are inserted already finished (they run synchronously). A function run's parent_id is the action or automation run that called it.
- POST /runs/{id}/undo stays; refused with 409 for any kind but action.

Health: keep /healthz (chart probes and smoke use it).
- Its status code reflects the API alone: a dead worker must never make Kubernetes restart API pods.
- Its body adds worker: {last_seen, ok}, ok = heartbeat within the threshold. The worker writes the heartbeat.
- The smoke check asserts body.worker.ok; probes keep reading the status code only.

Tests:
- a sync run and an action run never share an id; GET /runs/{id} returns each with its kind.
- an action calling a function: the function run's parent_id is the action run's id, digest matches the published version.
- POST /runs/{id}/undo on a sync run -> 409.
- stop the worker: /healthz stays 200, body.worker.ok turns false within the threshold.
