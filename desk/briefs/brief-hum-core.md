# Hum Core — project brief

Legacy project brief from 2026-06-02. Its 5WH1+ sections were split into atoms
under `desk/atoms/`; what remains here is prose that does not answer a single
5WH1+ question and therefore is not atomizable as-is.

## Patterns

- **4-Zone Model**: `raw/` (immutable origin), `wiki/` (truth), `desk/` (active work), `drawers/` (deferred) — enforced by topology checks in the compiler.
- **Desk-as-workbench**: All active issues, gates, tasks, and pills live under `desk/`; resolved items are deleted, not archived.
- **Autopoietic cycles**: A self-maintaining loop detects perturbations, creates cycles, pauses at Gates for human approval.
- **Ritual-as-code**: Initialization and execution rituals are codified in `desk/STANDARDS.md` as ordered step sequences.
- **Dependency inversion**: Domain layers never import infrastructure; infrastructure is injected via registry.
- **Pydantic schemas at layer boundaries**: `contracts.py` / `models.py` files for all inter-process data; never bare `dict`.

## State of maturity

Active. The `wiki-compiler build` and `wiki-compiler audit` pipelines are functional. The autopoiesis cycle (`wiki-compiler run`) works but currently has no active cycles. The desk/standards system, zones, and drawer organization are well-established. The OWL ontology (`hum.owl`) at 63KB is substantial. Open work includes: split boundary cleanup (ongoing), kgdb extraction, sldb model completion, and multiple deferred items in `drawers/`. The `wiki-compiler` package itself (`src/wiki_compiler/`) has 21 submodules and an adapter architecture.

## Open questions

- What is the exact relationship boundary between this package and the externalized `kgdb`/`ontology`/`sldb` packages? Multiple drawers and recent commits suggest the split is not fully resolved.
- Whether the `hum` package (`src/hum/decorators.py` with a single `wiki_exempt` decorator) is vestigial or has a planned future scope.
- Whether the autopoiesis cycle is production-ready or still experimental given the Board states "No active autopoietic cycles are running."
- What the `src/looting/`, `src/markov_entropy/`, and `src/structural_abstraction/` packages contain and how they relate to the core compiler — not inspected in this pass.

## References

- `README.md` — Project overview and 6-step workflow
- `AGENTS.md` — Agent initialization protocol and tools
- `pyproject.toml` — Package metadata and dependencies
- `desk/STANDARDS.md` — Execution framework and rituals
- `wiki/Index.md` — Wiki front page and content map
- `hum.owl` — OWL ontology (63KB)
- `src/wiki_compiler/` — Core compiler package
- `src/hum/` — Wiki compliance decorators
- `desk/autopoiesis/Board.md` — Autopoiesis cycle status
- `drawers/` — 20 deferred items indicating active ideation
