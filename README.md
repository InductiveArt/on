# on

Acceptance testing moves out of the deploy repo into ontology-platform, and examples/demo is replaced by a fixture built for this purpose.

WHAT IS WHAT

- Release gate. The full acceptance suite. It runs once per platform version in ontology-platform CI, on a throwaway kind cluster. A red run means the version is never published.
- Smoke check. A short, read-only subset of the suite. It runs in every environment after each Argo CD sync, as a PostSync Job shipped inside the chart. It never writes anything into an environment.
- Fixture. Client content owned by the platform team, used only by the release gate. It is published exactly as a client publishes. It is not an example and not documentation.
- lab-source. A fake source system built for the fixture: deterministic data, plus a few control endpoints so the suite can trigger the cases it must prove.
- Deploy repo. Describes one environment: the chart version it runs and its values. It holds no test code.

DELETE

- examples/demo and examples/ entirely. Nothing is moved from it; the fixture is written fresh.
- Every test file and test Job manifest in the deploy repo.

LAYOUT (ontology-platform)

acceptance/
  fixture/
    lab-source/        fake source system: its own pyproject, its own image, a k8s manifest
      k8s/             Deployment + Service for the kind cluster (not part of the chart)
    lab/               client content, same layout as client-telecom
      functions/       package lab-functions
      pipeline/        package lab-pipeline
      ontology, sources, syncs, schedule, automation, egress policy documents
  tests/
    gate/              release gate scenarios, one module per scenario
    smoke/             read-only checks used by the PostSync Job
  pyproject.toml       acceptance suite: depends on ontology-cli, an HTTP client, pytest. Nothing else from the platform.
  Dockerfile           acceptance image: suite + fixture/lab + ort

1. lab-source (the fake source system)

- Domain: a lab. Instruments and their measurements.
- Fixed seed at startup: 3 instruments, 10 measurements, one measurement outside its instrument's range, one with a null value.
- Serves GET /instruments and GET /measurements as JSON with an updated_at cursor for incremental reads.
- Requires an API key header. The key is a fake value from a Kubernetes Secret. lab-source records every request it receives, so the suite can prove credentials reach only their own domain.
- Control endpoints, used only by the suite:
  POST /measurements           appends one row
  GET  /redirect-out           302 to a host outside the egress policy
  GET  /_requests              the recorded request log
  POST /_reset                 back to the seed
- No randomness, no clock in the data: the same calls give the same rows.
- Built as its own image, pinned by digest, loaded into kind, deployed from fixture/lab-source/k8s/ by the gate. The chart never contains it.

2. lab (the fixture client content)

Smallest content that touches every kind once. Use the same layout and document shapes as client-telecom.

- egress policy lab-source: host and port of the lab-source Service.
- source lab-source: base_url, port, auth = API key from the Secret.
- sync lab-instruments and sync lab-measurements: both name source lab-source.
- pipeline package lab-pipeline (version from pyproject): raw measurements in, cleaned measurements out (unit conversion, rows with a null value dropped).
- function package lab-functions (version from pyproject): check_range(value, min, max) -> bool.
- ontology:
  type Instrument, fed by the lab-instruments dataset
  type Measurement, fed by the lab-pipeline output
  link Instrument -> Measurement on instrument_id
  action flag_measurement: sets flagged = true, validated by lab-functions check_range, referenced with a caret range ^1.0
  action mark_needs_calibration: sets Instrument.status = needs_calibration
- automation: when a Measurement becomes flagged, run mark_needs_calibration on its linked Instrument.
- schedule lab-measurements-every-minute: target {kind: sync, name: lab-measurements}, cron every minute.

3. Release gate scenarios (tests/gate, run in this order against the platform URL with a token)

The suite is black-box: it publishes with `ort publish` and checks everything over HTTP. It imports no platform package other than ontology-cli. If a scenario needs platform internals, stop and report it as a platform gap.

  auth            no token -> 401; unknown token -> 401; valid token -> its principal name
  publish         ort publish fixture/lab -> every kind uploaded and activated, author = token name
  dangling        a sync naming a missing source is refused at activation
  egress          a sync reaching /redirect-out fails with an egress refusal; /_requests shows the API key only on lab-source requests
  sync            POST run -> 202 queued; wait -> success; Instrument count = 3, Measurement raw rows = 10
  incremental     POST /measurements, rerun sync -> one more row; rerun with no change -> count unchanged
  pipeline        run -> success; cleaned output has 9 rows; the output version records pipeline version, digest and input versions
  action          apply flag_measurement via the API -> item edited, author = token name
  function range  with lab-functions 1.0.0 the execution records 1.0.0; publish 1.1.0 -> the next execution records 1.1.0; yank 1.1.0 -> back to 1.0.0; publishing 1.2.0 with a parameter removed is refused
  automation      after flagging, the linked Instrument reaches status needs_calibration within a timeout
  schedule        a run with author "scheduler" appears within 90 seconds
  rollback        activate the previous lab-pipeline version -> the next build records that version

Each scenario starts by calling POST /_reset on lab-source where it depends on source data.

4. Release gate in CI (ontology-platform)

  1. Build platform images, the acceptance image and the lab-source image; record digests.
  2. Create a kind cluster.
  3. Install the chart from this commit with those digests.
  4. Create the token Secret with a value generated in the job (never committed), and the lab-source API key Secret with a fake value.
  5. Deploy lab-source from fixture/lab-source/k8s/.
  6. Run the acceptance image with tests/gate against the platform URL.
  7. Green only: publish the chart (OCI, version = platform version) and the images.

The same steps run locally through one script, so a laptop and CI run the same gate.

5. Smoke check (in the chart)

- A Job annotated argocd.argoproj.io/hook: PostSync, behind the value smoke.enabled (default false).
- Uses the acceptance image of the same release, pinned by digest in the chart, and runs tests/smoke.
- Read-only: health, one authenticated GET, worker liveness. If no endpoint exposes worker liveness, report it as a platform gap; do not read the database.
- Token: a named token "smoke" from a Secret whose name is given in values.
- Never publishes, never runs a sync, never touches the fixture.
- A failed Job fails the sync. Rollback is reverting the chart version in the deploy repo.

6. Deploy repo

- Keeps only the Argo CD Application pinning the chart version and values.yaml (with smoke.enabled: true and the smoke token Secret name).
- All acceptance code and test manifests removed.

RULES

- No suppressions, no skipped tests. A test you cannot write honestly yet goes in docs/backlog.md with its trigger.
- No platform internals in acceptance/. A need for one is a platform gap, reported.
- Unit and integration tests keep their own in-code data and never load the fixture.

COMMITS (clean gate each)

  ontology-platform 1: delete examples/, add acceptance/fixture (lab-source + lab).
  ontology-platform 2: add acceptance/tests/gate, the gate script and the CI workflow.
  ontology-platform 3: add tests/smoke, the acceptance image digest and the PostSync Job to the chart.
  deploy repo: remove test code, set smoke.enabled and the Secret name.

CHECKS

- The gate script on a fresh kind cluster runs every scenario green.
- grep acceptance/ for imports of platform packages other than ontology-cli: none.
- grep the deploy repo for test code: none.
- Bump the chart version in the deploy repo on local kind: the PostSync Job runs the acceptance image of that version and passes.
