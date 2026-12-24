# on

Agreed on the four points, with one correction and an order.

Correction to point 3:
- No separate function-invocation history route. A function execution is a run in the existing run history: kind=function, name=<package>.<function>, with resolved version, digest, outcome, duration, and the parent run (the action or automation run that called it). Read through GET /runs?kind=function&name=... and GET /runs/{id}. One history, one shape.
- Worker liveness: the worker writes a heartbeat (timestamp) every few seconds; the existing GET /health reports {api: ok, worker: {last_seen, ok}} with ok = last_seen within a threshold. No new endpoint. The smoke check asserts worker.ok from /health; it never reads the database.
- Tests: an action calling a function produces a function run whose parent is the action run and whose digest matches the published version; stopping the worker turns worker.ok false within the threshold.

Order:
1. Point 3 first: the upgrade scenario's digest check and the smoke check both read it.
2. Point 1 next (independent).
3. Point 2's code may land now; it logs skipped-by-absence until a previous release exists and first runs for real at v0.2.0.
4. Point 4 waits for the first release, which waits for the registry owner to be confirmed. Do not set CHART_REGISTRY or publish before that.

Commit each with a clean gate.
