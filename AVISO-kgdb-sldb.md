# Aviso — kgdb fue absorbido por sldb (2026-09-20)

**No hay nada que hacer acá.** El wiki compiler importa kgdb en `src/wiki_compiler/`:

```
kgdb.contracts.node       Edge, KnowledgeNode, SystemIdentity
kgdb.graph                add_knowledge_node, load_knowledge_node, save_graph
kgdb.query.executor       execute_query
kgdb.query.server         query_main
```

Los contratos y el lenguaje de query ahora son re-exports de sldb — una sola clase por concepto
en el ecosistema, no dos que se parecen. El ejecutor sobre networkx y el query server de
JSON-lines siguen implementados en kgdb, porque sldb no depende de networkx.

Verificado el 2026-09-20: `tests/test_query_cli.py` y `tests/test_registry_and_query.py` pasan
(7 tests, con `PYTHONPATH=../tools/ontology/src`; sin eso no coleccionan, pero por un
`ModuleNotFoundError: ontology` que no tiene nada que ver con esto).

Para código nuevo: `sldb.store.graph` / `sldb.api.graph`. Mapa completo en
`hum-ecosystem/tools/kgdb/README.md`.
