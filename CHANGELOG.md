# Changelog

## Unreleased

- Website: distinct examples of unit, answer-meaning and score changes, with explicit consequences for existing data; format-neutral feature and audience copy.
- Semantic architecture: versioned, multiple item attachments for SSSOM mappings, taxonomies and ontology graphs; target projections retain source context and report loss. MII PRO is an explicit profile integration target, not a current conformance claim.
- Editor: minimal item-level Semantics dialog entry point for existing codes, with explicit Save/Cancel behavior (Done/Escape). The dedicated SSSOM/graph workspace remains in development.

- Licence: the software is proprietary (all rights reserved); the documentation and the synthetic examples are published under CC BY-NC-ND 4.0.
- The repository contains documentation only; source code, web editor, tests and build files stay private.

## 0.1.0 – internal

- Spec format (YAML/JSON) for instruments: groups, items, code lists, units, ranges, enable_when, terminology codes, scores with reverse items, proration and interpretation bands.
- Outputs: CDISC ODM 1.3.2 metadata, FHIR R4 Questionnaire (SDC), REDCap data dictionary.
- Answers: ODM ClinicalData and FHIR QuestionnaireResponse with computed scores.
- OIDs: readable symbolic scheme, or numeric scheme below your own root with a lock file that keeps OIDs stable across versions.
- `diff`: change log between two versions, classed as breaking, additive or editorial, with a suggested version number.
- `import-odm`: turn existing ODM 1.3.x forms into specs.
- `xsd`: validation against the official CDISC schema (optional, needs lxml).
- Web editor: edit, fill and score, export and compare specs in the browser. Runs the package itself via Pyodide; nothing is uploaded.
  The main view is the Flow view: questions on a spine, conditions as arcs ending in a gate, scores as rails, an inspector and a condition editor. Self-hosted fonts (Newsreader, Geist, Geist Mono, OFL).
- Text-in/JSON-out API used by the web editor; same output as the command line (tested).
