# on

Addendum to the acceptance prompt: the platform axis.

The gate so far moves client content on a fixed platform. Add the other axis: the platform moves under client content that is already published and running. A platform change is breaking if content that version N-1 accepted and ran is refused by N or behaves differently on N.

1. Contract surfaces, each with a snapshot committed in ontology-platform:
   - JSON schema of every document kind (ontology, source, sync, schedule, automation, egress policy)
   - OpenAPI spec of the HTTP API
   - ontology-sdk public names and signatures (extend the existing CONTRACT snapshot)
   - runtime: Python minor version and the libraries the sandbox provides to function code
   CI regenerates each snapshot and classifies the diff. Additive (new optional field, new endpoint, new name): passes. Breaking (removed or renamed field or name, new required field, changed type, changed Python minor): fails unless the contract number is bumped in the same commit.

2. Supported window:
   - The platform declares the contract versions it accepts, e.g. [1, 2].
   - Every publish records the contract the content was built against (from the ontology-sdk version in the package lock, and a contract field in each document).
   - Content outside the window is refused at upload with a message naming the window. Never partially run.
   - Dropping a contract from the window is itself a breaking change: it ships only with a contract bump and an entry in docs/upgrading.md.

3. Fixture at the floor: acceptance/fixture/lab is built against the oldest contract in the window, so the gate proves the oldest supported client still works.

4. New gate scenario "upgrade", run before the others:
   1. Install the previous released chart from OCI on the kind cluster.
   2. Publish the fixture with the previous release's ort. Run syncs, the pipeline, an action. Record item counts, active versions, run history.
   3. Upgrade the chart to the candidate. Do not republish.
   4. Assert: active pointers unchanged, item counts unchanged, run history readable, previously published function versions still execute and record the same digest, a new sync run and pipeline run succeed, the scheduler keeps firing.
   5. Publish the fixture again with the candidate's ort: accepted, no change detected (same digests).
   The first release has no previous version: the scenario reports skipped-by-absence in the gate log, never a pytest skip, and runs from the second release on.

5. Order of the gate: upgrade, then the existing scenarios on a fresh install.

Check: rename a field in a document schema without bumping the contract -> CI fails on the snapshot diff. Change a migration so it drops a column the previous release wrote -> the upgrade scenario fails.
