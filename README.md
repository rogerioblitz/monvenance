# Monvenance

**Standardised, versioned clinical forms from one spec.**

![Status](https://img.shields.io/badge/status-0.1%20internal-6e7781)
![Software](https://img.shields.io/badge/software-proprietary-6e7781)
![Licence](https://img.shields.io/badge/docs-CC%20BY--NC--ND%204.0-6e7781)

A questionnaire or clinical form is written once, as a small YAML file. Monvenance turns it into the formats that clinics, studies and data integration centres use, keeps every object's identifier stable across versions, computes scores, and shows what a new version breaks.

This repository documents the spec format, the mappings and the identifier scheme. The software itself is proprietary and not published here.

```
                       ┌─> CDISC ODM 1.3.2          (EDC, study metadata)
spec.yaml ─ validate ──┼─> FHIR R4 Questionnaire    (SDC; portals, HIS, FHIR servers)
   │                   └─> REDCap data dictionary   (research)
   │
   ├─ answers.json ──> ODM ClinicalData + FHIR QuestionnaireResponse (with scores)
   └─ spec v2 ───────> change log: breaking / additive / editorial + version bump
```

## Why

Clinical forms live a long time and change often. When a form exists as a PDF, a form in the hospital information system, a REDCap project and an ODM file, the copies drift apart, identifiers change with every edit, and nobody can say whether data from version 1 and version 2 can be pooled. Monvenance keeps a single source and derives everything else from it, deterministically.

## What it does

| Function | Result |
|---|---|
| Validate | checks a spec before anything is written: unique ids, existing code lists with matching types, `enable_when` pointing to earlier items and valid codes, scores on numeric items only, non-overlapping score bands |
| Build | CDISC ODM 1.3.2 metadata, FHIR R4 Questionnaire (SDC) and a REDCap data dictionary from the same spec |
| Respond and score | ODM ClinicalData and FHIR QuestionnaireResponse with computed scores, including reverse items and proration |
| Compare versions | a change log between two versions, classed as breaking, additive or editorial, with a suggested version number |
| Import | existing ODM 1.3.x forms back into editable specs |
| Reproduce | the same spec gives byte-identical files when the build timestamp is fixed |

The same functions run in a command line tool and in a browser-based editor that processes everything locally; nothing is uploaded.

## The spec

```yaml
instrument: {id: daily-checkin, title: Daily Check-in (demo), version: 1.0.0, language: en}

codelists:
  agreement4:
    type: integer
    options:
      - {code: 0, label: Not at all}
      - {code: 3, label: Very much}   # optional: concept + concept_system for a LOINC answer code

groups:
  - id: mood
    title: Energy and mood
    items:
      - {id: low_mood, text: I felt low or down., codelist: agreement4, required: true}
      - id: talked
        text: Did you talk to someone about how you feel?
        codelist: yesno
        enable_when: {item: low_mood, op: ">=", value: 2}

scores:
  - id: strain
    method: sum                       # or mean
    items: [sleep_rested, energy, low_mood, tense]
    reverse: {items: [sleep_rested, energy], max: 3}
    min_answered: 3                   # prorate when one item is missing
    bands: [{min: 0, max: 3, label: low}, {min: 4, max: 7, label: moderate}, {min: 8, max: 12, label: high}]
```

The full example is [examples/daily-checkin.yaml](examples/daily-checkin.yaml), with a second version and sample answers next to it. It is a demo written for this project, not a validated instrument.

What each part becomes:

| Spec | ODM 1.3.2 | FHIR R4 / SDC | REDCap |
|---|---|---|---|
| group | `ItemGroupDef` | `group` item | section header |
| item | `ItemDef` + `Question` | question item, `linkId` = id | field |
| code list | `CodeList` + `Decode`, `Alias` for concepts | `answerOption` + `ordinalValue` | `radio` choices |
| `unit`, `min`, `max` | `MeasurementUnit`, `RangeCheck` | `questionnaire-unit`, `minValue`, `maxValue` | field note, validation min/max |
| `codes` (LOINC, SNOMED CT …) | `Alias` | `code` | field annotation |
| `enable_when` | `ConditionDef` (collection exception) | `enableWhen`, `enableBehavior` | branching logic |
| score | `MethodDef` (Computation) + computed `ItemDef` | read-only item with `calculatedExpression` | `calc` field |

## Semantic architecture and modular exchange

The next semantic layer attaches multiple versioned mapping sets, taxonomy paths
and ontology graph contexts to each stable item identity, including HiTOP
hierarchies. SSSOM remains the mapping master; FHIR ConceptMap is a target
projection, with provenance and explicit reports of unsupported relationships.
Full ontology axioms stay in referenced graph artifacts.

This is a **design direction**, not functionality of the current code-list
model. SSSOM/graph import, ConceptMap export and profile-specific MII PRO support
are not implemented yet. Germany’s MII PRO module is an explicit national
profile integration target. Generic FHIR output alone is not a conformance claim.
See [Item semantics and modular exchange](docs/semantic-architecture.md) for the
attachment contract, availability, adapter boundaries and delivery sequence.

## Identifiers (OIDs)

Every ODM object needs an OID, and that OID should never change while the object means the same thing. Monvenance has two schemes ([details](docs/oid-scheme.md)):

- **Symbolic** (default): `I.DAILY_CHECKIN.LOW_MOOD`, derived from the ids. It needs no state.
- **Numeric**: dotted numbers below a root arc the user owns. The numbers are recorded in a lock file next to the spec. Items keep their OID when they move, and numbers of removed items are never reused.

## Versions

A comparison of two versions classes every change by what it does to data that was already collected:

| Class | Meaning | Examples |
|---|---|---|
| Breaking | old answers can no longer be read the same way | item removed, type changed, answer code removed or relabelled, score changed |
| Additive | old answers stay valid | item, option or score added |
| Editorial | no effect on data | wording, order or descriptions changed |

The comparison also suggests the next version number and can stop a CI pipeline on breaking changes.

## Instruments and licences

Real questionnaires are kept separately from the tool, because many instruments are copyrighted. An instrument is only published after its licence has been checked (see [forms/README.md](forms/README.md)). This repository contains no copyrighted questionnaire and no terminology content.


## Availability and consulting

The Monvenance software is available under a commercial licence, for pilots and in consulting projects.

| Area | Focus |
|---|---|
| Form portfolios | one reviewed source for forms in the hospital information system, patient portals and research databases |
| Standards | CDISC ODM, HL7 FHIR Questionnaire (SDC) and REDCap from the same spec |
| Versioning | stable identifiers and documented changes, so that data from different versions can be pooled |
| Migration | importing existing ODM forms and moving them to a maintained single source |

**Website:** [rogerioblitz.github.io/monvenance](https://rogerioblitz.github.io/monvenance/) · **Contact:** [rogerioblitz.com](https://rogerioblitz.com/#contact)

## Notes

- This repository contains documentation and synthetic examples only. Source code, web editor, tests and build files are not part of it.
- CDISC ODM, HL7 FHIR, REDCap, LOINC and SNOMED CT are trademarks of their respective owners. Monvenance is independent work and is neither a product of these organisations nor endorsed by them.

## Licence

Text, diagrams and examples © 2026 Dr. Rogério Blitz, licensed under [CC BY-NC-ND 4.0](LICENSE). You may share them unchanged, with attribution, for non-commercial use. For any other use, please ask. The software is proprietary; all rights reserved.
