---
pill_type: model
scope: global
language: en
nature: implementation
bound_to: owl-phase1-parallel-run, owl-phase2-quadstore-primary
created: "2026-04-17"
lifecycle: current
---

# Pydantic → OWL Model Mapping

## Core Classes

| Pydantic | OWL |
|----------|-----|
| `KnowledgeNode` | `owl:NamedIndividual` |
| `SystemIdentity.node_id` | `hum:node_id` (annotation) |
| `SystemIdentity.node_type` | `rdf:type` |
| `Edge.target_id` | Object property value |
| `Edge.relation_type` | `owl:ObjectProperty` |

## Facets → Annotations

| Facet | OWL Property |
|-------|-------------|
| `SemanticFacet.intent` | `rdfs:comment` |
| `SemanticFacet.raw_docstring` | `hum:raw_docstring` |
| `ComplianceFacet.status` | `hum:has_compliance_status` |
| `ComplianceFacet.failing_standards` | `hum:failing_standards` |
| `ADRFacet.decision_id` | `hum:decision_id` |
| `ADRFacet.status` | `hum:has_decision_status` |
| `GitFacet.blob_sha` | `hum:blob_sha` |
| `GitFacet.status` | `hum:has_git_status` |

## Relation Types → ObjectProperties

```python
RELATION_TYPES = {
    "contains":     "hum:contains",
    "depends_on":   "hum:dependsOn",
    "reads_from":   "hum:readsFrom",
    "writes_to":    "hum:writesTo",
    "documents":    "hum:documents",
    "transcludes":  "hum:transcludes",
    "extends":      "hum:extends",
    "implements":   "hum:implements",
}
```

## Node Types → Classes

```python
NODE_TYPES = {
    "directory":     "hum:Directory",
    "file":          "hum:File",
    "code_construct": "hum:CodeConstruct",
    "doc_standard":  "hum:DocStandard",
    "concept":       "hum:Concept",
    "index":         "hum:Index",
    "how_to":        "hum:HowTo",
    "adr":           "hum:ADR",
    "reference":     "hum:Reference",
    "faq":           "hum:FAQ",
    "selfDoc":       "hum:SelfDoc",
}
```

## Compliance Status → Individuals

```python
COMPLIANCE_STATUS = {
    "planned":     "hum:Planned",
    "scaffolding": "hum:Scaffolding",
    "mocked":      "hum:Mocked",
    "implemented":  "hum:Implemented",
    "tested":      "hum:Tested",
    "exempt":      "hum:Exempt",
}
```

## Reference

- `src/wiki_compiler/contracts/node.py`
- `src/wiki_compiler/contracts/base.py`
- `wiki/adrs/003_owl_integration.md` (Pydantic Schema Integration)
