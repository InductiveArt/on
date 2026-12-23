# on

Fixture layout: acceptance/fixture. Apply the same client layout to client-telecom in the same change; the two must be identical.

WHAT IS WHAT

- lab/ is client content: exactly what a client repo holds, published with ort like any client. It is not an example and not documentation.
- lab-source/ is the fake source system the fixture reads from. It is a separate system, so it sits beside lab/, never inside it.
- Two kinds of folder live in lab/:
  documents: plain files describing one resource each (source, sync, schedule, automation, egress policy, ontology)
  packages: code with its own pyproject, version and build (functions, pipelines)

LAYOUT

acceptance/fixture/
  lab/
    client.toml
    ontology/
      types.toml
      links.toml
      actions.toml
    sources/
      lab-source.toml
    egress-policies/
      lab-source.toml
    syncs/
      lab-instruments.toml
      lab-measurements.toml
    schedules/
      lab-measurements-every-minute.toml
    automations/
      flag-needs-calibration.toml
    functions/
      lab-functions/
        pyproject.toml
        src/lab_functions/
    pipelines/
      lab-pipeline/
        pyproject.toml
        src/lab_pipeline/
  lab-source/
    pyproject.toml
    src/lab_source/
    Dockerfile
    k8s/

NAMING RULES

1. Each kind folder is the kind name in plural, the same word as its API collection: sources, egress-policies, syncs, schedules, automations, functions, pipelines.
2. ontology/ is singular because there is exactly one ontology per client (see ONTOLOGY). It is the only singular folder.
3. A document's file name is its resource name: syncs/lab-instruments.toml defines sync lab-instruments. No name field that can disagree with the file name.
4. Every package is its own subfolder, even when it is the only one: functions/lab-functions/, pipelines/lab-pipeline/. Its name and version come from its pyproject.
5. No folder-to-kind translation table in ort: the folder name is the kind.

ROOT MANIFEST: client.toml

- Holds only the client name and the contract version the content is built against.
- Holds nothing about an environment: no platform URL, no token, no namespace. Those come from ort's own configuration at publish time, so the same content publishes unchanged to kind, staging or a client environment.
- One root file only. Report what imports.toml holds:
  if it lists dependencies, they move into each package's pyproject and imports.toml is deleted;
  if it holds something else, say what and why it cannot live in client.toml or a package, before keeping it.

ONTOLOGY

- One ontology per client, per environment. An ontology is the boundary of what one organization sees; we run one client per environment, so a second ontology has no use today.
- ontology/ is split by file for readability (types, links, actions). ort merges the files into one ontology document at publish: one digest, one active pointer, named after the client in client.toml.
- Activation refuses a second ontology name in the same environment, with a message naming the existing one.
- docs/backlog.md entry: multiple ontologies per environment. Trigger: one installation hosting more than one organization. Design: one ontology per organization plus shared ones for joint work, no links across ontologies, a type moves between ontologies only through an explicit migration.

CONTENT (smallest set that touches every kind once)

- egress-policies/lab-source: host and port of the lab-source Service.
- sources/lab-source: base_url, port, auth = API key read from a Secret.
- syncs/lab-instruments, syncs/lab-measurements: both name source lab-source.
- pipelines/lab-pipeline: raw measurements in, cleaned measurements out (unit conversion, null values dropped). Version from pyproject.
- functions/lab-functions: check_range(value, min, max) -> bool. Version from pyproject.
- ontology/types: Instrument (fed by the lab-instruments dataset), Measurement (fed by the lab-pipeline output).
- ontology/links: Instrument -> Measurement on instrument_id.
- ontology/actions: flag_measurement (sets flagged = true, validated by lab-functions check_range referenced as ^1.0), mark_needs_calibration (sets Instrument.status = needs_calibration).
- automations/flag-needs-calibration: when a Measurement becomes flagged, run mark_needs_calibration on its linked Instrument.
- schedules/lab-measurements-every-minute: target {kind: sync, name: lab-measurements}, cron every minute.

LAB-SOURCE

- Fixed seed: 3 instruments, 10 measurements, one out of range, one with a null value. No randomness, no clock in the data.
- GET /instruments, GET /measurements with an updated_at cursor.
- Requires an API key header (fake value from a Secret) and records every request it receives.
- Control endpoints for the suite only: POST /measurements, GET /redirect-out (302 to a host outside the egress policy), GET /_requests, POST /_reset.
- Own image pinned by digest, deployed by the gate from k8s/. Never part of the chart.

CONTRACT

- The folder layout and the client.toml fields are part of the client contract: add them to the contract snapshots, so renaming a kind folder or a manifest field counts as a breaking change.
- lab/ is built against the oldest contract in the supported window.

DELETE

- examples/ entirely. Nothing is moved from it.
- imports.toml, unless the report above justifies it.

CHECKS

- ort publish on lab and on client-telecom runs the same discovery code with no per-repo branch.
- grep ort for a folder-to-kind mapping: none.
- A document whose file name differs from a name field inside it cannot exist: there is no name field.
- Publishing a second ontology name to the same environment is refused with a message naming the existing one.
- Renaming syncs/ to sync/ without a contract bump fails the contract snapshot in CI.
