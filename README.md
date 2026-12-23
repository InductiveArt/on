# on

**Functions: semver versions, and callers choose an exact pin or a caret range. Transforms: no versions to pin at all. The transforms package becomes the pipeline, and publishing it activates it.**

This replaces two things I said earlier. Functions are no longer referenced by digest with the CLI rewriting paths, and the pipeline no longer pins transform digests.

## Functions

The `1.2.0` approach is right, as long as it comes with the guards Palantir leaves to discipline:

- **The version comes from `[project] version` in the package's pyproject.** It already exists, so there's no second place to write it. The digest is still the identity underneath. A version is a label fixed to one digest forever, so publishing `1.2.0` again with different content is refused.
- **Callers name the package, the function and a version.** The version is either exact (`1.2.0`) or a caret range (`^1.2`). The document in the repo then is the uploaded document, with nothing rewritten.
- **A range resolves when the call runs**, to the highest built version that satisfies it and hasn't been yanked. A major version never upgrades automatically.
- **The platform checks compatibility mechanically, where Palantir relies on discipline.** A minor or patch release whose signature breaks a caller (a removed or retyped parameter, a changed output) is refused at publish. Palantir's docs admit that accidental breaks in minor releases happen. Here they can't happen.
- **Every execution records the exact version and digest it ran.** The history stays exact even with ranges.
- **Yanking is the rollback for ranged callers.** Yanking `1.3.0` sends every `^1.2` caller back to `1.2.x` immediately. Exactly pinned callers never move.

## Transforms

Don't take ranges here. When a function changes, the next answer changes. When a transform changes, stored data changes, so an automatic upgrade would rewrite datasets without anyone deciding to. A transform also has one consumer, its pipeline, usually in the same repo. Pinning one thing to another inside the same repo is ceremony that buys nothing.

So do what Foundry does. In the SDK, transforms already declare their `Input` and `Output` and are gathered into a `Pipeline`. The package is the pipeline: one artifact, one version, one active pointer.

```
ort publish pipeline orders   (package version 2.4.0)
  build job ──> built
  activate ──> active pointer = 2.4.0
schedule fires ──> worker builds outputs with 2.4.0
  each dataset version records: pipeline 2.4.0, digest, inputs read
rollback: ort activate pipeline orders 2.3.1
```

- Drop `transform` as a separately published kind, and drop the separate pipeline document. A schedule names the pipeline.
- Every output dataset version records which pipeline version built it. That's lineage, and it gives you what pins would have given.
- A visual pipeline builder later would be a new kind beside it. It changes nothing here.

The rule underneath: whatever the caller reads at run time (functions) gets versions with optional ranges, and whatever writes stored data (pipelines) gets one active version, recorded on everything it produced.

Copy-paste for the agent:

```
Supersedes the digest-pin design for functions and transforms.

Functions
- Version = [project] version from the package's pyproject. A version is bound to one digest forever; republishing an existing version with different content is refused.
- A reference has three fields: package (the pyproject name), function, version. version is either exact ("1.2.0") or caret ("^1.2"). The repo document is uploaded unchanged; no CLI rewriting.
- A range resolves when the call runs, to the highest built, non-yanked version that satisfies it. A major version is never picked up automatically.
- Publishing a minor or patch is refused if any function's signature is incompatible with the previous version in that major line (removed or retyped parameter, changed output).
- Every execution records the resolved version and digest.
- `ort yank function <package> <version>` withdraws a version from range resolution. Exact pins to it keep working.
- Activating an ontology refuses a reference that no built version satisfies.

Transforms
- Remove `transform` as a separate kind and remove the separate pipeline document. A pipeline is one package: its transforms with their Input/Output, gathered by the SDK's Pipeline. Version from pyproject.
- pipeline is a top-level kind: build job, active pointer, `activate` is the rollback. A schedule references the pipeline by name.
- Every output dataset version records the pipeline version and digest that built it, plus the input versions it read.
- No version ranges for pipelines.

Update statements 87 and 88 in place to say this, and remove the code paths for digest pins and CLI rewriting.

Tests:
- ^1.2 picks 1.3.0; yanking 1.3.0 makes it pick 1.2.x; an exact pin to 1.2.0 never moves.
- Publishing 1.4.0 with a removed parameter is refused.
- Activating pipeline 2.3.1 after 2.4.0 makes the next build record 2.3.1 on its outputs.
```

Those three tests are how you check for regret later. If any of them can't be written, a promise above isn't actually held by the code.
