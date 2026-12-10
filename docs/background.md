# Background

## The problem

Clinical forms live a long time and change often. The same form is needed in several systems, each with its own copy, its own identifiers and its own way of recording changes. Over time the copies drift apart, and it becomes unclear whether data collected with different versions can be pooled.

## Where Monvenance fits

Hospitals that digitise structured documentation and patient self-report need the same form in several systems: the hospital information system, a patient portal, a research database and the data integration centre. In Germany this is the core of the KHZG funding areas for structured documentation and patient portals. Monvenance produces these representations from one reviewed source. They are:

- FHIR Questionnaire for portals and FHIR-based systems
- ODM for EDC and metadata repositories
- a REDCap dictionary for research

When a version changes, it shows what that means for data already collected.

## Extending the same source

ODM, FHIR and REDCap are the currently implemented outputs, not the boundary of
the product. Import, export and profile validation should evolve as independent
adapters around the shared instrument definition. National health-data workflows,
including the MII PRO module, are an explicit integration target; generic FHIR
output alone does not establish profile conformance.

The planned item semantic layer supports multiple versioned mapping sets,
taxonomies and ontology graph references. SSSOM remains the mapping master;
FHIR ConceptMap is a target-specific projection. See the
[semantic architecture](semantic-architecture.md) for availability and boundaries.
