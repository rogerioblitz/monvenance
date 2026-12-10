# Item semantics and modular exchange

Status: design specification, 6 December 2026. This is the target architecture,
not a claim that the current Python package implements SSSOM import, graph
editing, ConceptMap generation or MII PRO conformance. The website introduces
this direction first. The editor provides an item-level Semantics entry point;
its current editing capability remains the existing list of terminology codes.

## One item, several semantic contexts

An item has a stable local identity independent of its text, its display order
and its target representation. It may have any number of semantic attachments:
terminology mappings, taxonomy paths, ontology entities and graph contexts.
An attachment is not limited to a SNOMED CT / LOINC pair or to an equivalent
coding in a FHIR Questionnaire. It may connect an item to several nodes in
several ontologies, including a versioned HiTOP factorization with multiple
levels and parents. Preserve the particular factorization; do not merge
alternative hierarchies into a single implied tree.

Keep the layers separate:

1. **Instrument definition:** item identity, wording, answer definitions,
   collection logic and score definitions.
2. **Semantic attachments:** links from the stable item identity to versioned
   mapping sets, selected records and graph contexts.
3. **Semantic master:** original SSSOM mapping records and metadata, plus
   referenced taxonomy / RDF / OWL artifacts when needed.
4. **Target adapters:** projections into supported formats and profiles,
   accompanied by an explicit report of unsupported or approximated content.

The item inspector offers one understated **Semantics** action. It opens the
item's semantic workspace; graph editing belongs there, not on the question
flow. Flow arcs continue to mean collection logic and score rails continue to
mean scoring. No new graph edges are drawn over them.

## Proposed attachment contract

The following is a synthetic design example, **not an accepted v0.1 spec**.
Names and identifiers are illustrative, not clinical or HiTOP content.

```yaml
# Proposed future fields; do not pass to the current loader as supported input.
semantic_sources:
  wellbeing_map:
    format: sssom-tsv
    path: semantics/wellbeing.sssom.tsv
    mapping_set_id: https://example.org/mappings/wellbeing
    version: 1.0.0
    sha256: "<digest of the original artifact>"
  wellbeing_graph:
    format: rdf-turtle
    path: semantics/wellbeing.ttl
    version: 1.0.0
    sha256: "<digest of the original artifact>"

groups:
  - id: wellbeing
    items:
      - id: low_mood
        text: I felt low or down.
        semantics:
          subject_id: https://example.org/instruments/checkin/items/low_mood
          attachments:
            - source: wellbeing_map
              # A stable record selector, not TSV line numbers.
              records: [item-related-domain]
            - source: wellbeing_graph
              roots: [https://example.org/domains/wellbeing]
```

A semantic source registry avoids embedding a whole ontology into each item.
References resolve against a project-local package or an explicit user import;
opening a form must not fetch arbitrary remote IRIs. An IRI identifies an
entity, and does not by itself grant permission to download ontology content.
Attachments retain provenance, license, source version and content digest.
Existing `codes` remains available for simple item/answer codings. It must not
be silently reinterpreted as a complete semantic graph.

The implementation must explicitly parse, validate, persist and export the new
fields. Currently unknown fields can remain in the editor's raw source without
being represented by the Python dataclasses: that is **not semantic support**.
A build must not imply that ignored attachments were validated or exported.

## SSSOM remains the mapping master

Keep the original SSSOM artifact and its metadata. Each mapping retains at
least its subject, predicate, object and mapping justification, with CURIE
expansion, source versions and provenance. Preserve optional metadata and
additional columns as supplied; local extensions need a declared schema and
must not be presented as standard SSSOM fields. Review state and export
eligibility must be explicit, not inferred from a missing flag.

Support multiple mapping sets and multiple records per item, including
many-to-many mappings and records that differ in justification or context.
Do not deduplicate records on subject/predicate/object alone. Use stable record
identifiers where present, or a documented content-derived record identity.

Keep exact, close, broad, narrow, related, hierarchical and negated relations
distinct, including their direction. A broad or related mapping must never
become an assertion of equivalence or an automatic score crosswalk. Codes
that do not exist in a licensed target terminology must not be published
under that terminology's official system URI.

SSSOM can supply the structured relationships that link an item to ontology
nodes and represent hierarchy edges. It does **not** substitute for all RDF/OWL
axioms, restrictions, blank-node structures or reasoning semantics. Keep those
in versioned graph artifacts, attached by reference. Importing mappings must
not flatten that context into a list of FHIR codings or free-text notes.

## Format and profile adapters

Each adapter declares supported inputs, outputs, versions, profile targets and
validators. Imports produce the common instrument model plus findings about
unmapped source constructs. Exports produce files plus a capability/loss report.
Unsupported features require an explicit review or stop the affected export;
they must not disappear silently. Targets that cannot embed a semantic layer
retain a reference and package the semantic master alongside the output.

For FHIR, use ConceptMap for representable mapping relationships and Provenance
for export/source activity, while retaining the original SSSOM master. A
Questionnaire item code is an entity reference, not a graph serialization.
Predicate translations are version-specific: FHIR R4 equivalence does not
preserve every SSSOM predicate or every per-record metadata field. Unknown
predicates must produce an unsupported-mapping finding, rather than defaulting
to `relatedto` or equivalence. Preserve the original relation and report every
approximation. No claim of lossless R4 conversion without that report.

The current package has ODM, FHIR R4 and REDCap exporters, ODM import, shared
spec checks and optional ODM XSD validation. These are the existing adapters;
the plugin/adapter registry described here is a target design, not an already
implemented extension API. Additional standards can be added without making
ODM the canonical model.

National profiles are a separate layer over a base format. Germany's MII
module **PROs, PROMs and derived metrics** is an explicit integration target.
Support requires version-pinned profile handling and validation of all relevant
resources, including score definitions/instances where required. Generic FHIR
Questionnaire / QuestionnaireResponse export alone does not establish MII PRO
conformance. Profile-specific exports and validation are not implemented yet;
there is no claim of certification or endorsement.

## Version review and migration

Instrument, mapping set, ontology and export profile versions are pinned
separately. Changing a mapping does not automatically change the item's local
identity, but it can change downstream interpretation and needs semantic review.
Record affected items, records, predicates, source/target versions and graph
references in the review. Changed meaning requires a new item identity with an
explicit predecessor relationship; moving or rewording the same item does not.

Keep raw responses and the instrument version used to collect them. A major
version bump does not migrate answers. Unit changes need an explicit conversion;
answer-code repurposing needs separate definitions; score changes need raw data
and a documented recalculation. New optional items have no historical answer;
absence must not be replaced with a score of zero.

The existing diff is a structural aid. It currently treats item text and coding
changes as editorial, range changes as additive, and new answer options as
additive. These classifications are not sufficient to establish clinical
comparability. The website therefore uses clearly labelled illustrative review
examples, states the actual data consequences, and requires review of changes
to meaning, response options, scoring and semantic context.

## Delivery sequence and acceptance

1. Website and minimal inspector entry point, with explicit availability labels.
2. Versioned attachment model, source packaging, preservation of unknown
   metadata and validation of references; fail explicitly on unsupported output.
3. Dedicated semantic workspace for import, review and graph context.
4. SSSOM projections, ConceptMap/Provenance export and target loss reports.
5. National profile adapters, including MII PRO, with pinned conformance tests.

Acceptance must cover multiple ontologies per item, branching and alternative
HiTOP hierarchies, many-to-many and negated relations, unresolved CURIEs,
provenance retention, source version changes and targets unable to express the
full semantics. Round trips must preserve the semantic master even when a
projection cannot. No ontology content or patient data is bundled with this
architecture document.

## Public references

- [SSSOM specification](https://mapping-commons.github.io/sssom/)
- [SSSOM predicates](https://mapping-commons.github.io/sssom/1.0/predicate_id/)
- [SSSOM mapping model](https://mapping-commons.github.io/sssom/1.0/spec-model/)
- [MII PRO implementation guide, 2026](https://www.medizininformatik-initiative.de/Kerndatensatz/KDS_PRO_2026/MIIIGModulPRO.html)
