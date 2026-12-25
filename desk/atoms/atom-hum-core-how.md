---
id: atom-hum-core-how
title: Hum Core — How it's made
five_wh_one_plus: how
tags:
- project:hum-core
- source:legacy-brief
- kind:mixed
provenance: atom-hum-core.md::How it's made
---

# Hum Core — How it's made

## Answer

Python 3.10+ with setuptools build. Core dependencies: Pydantic, PyYAML, NetworkX, owlready2, rdflib, kgdb (local), ontology (local), sldb (local). CLI entry via `wiki-compiler` console script pointing to `wiki_compiler.main:main`. Tests under `tests/` run with pytest. The wiki itself is the documentation surface. OWL ontology lives in `hum.owl` at root.
