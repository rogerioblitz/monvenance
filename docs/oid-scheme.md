# OID scheme

ODM identifies every object by an OID. Monvenance has two schemes. Both are deterministic: the same spec (and lock file) always gives the same OIDs.

## Symbolic (default)

Readable OIDs derived from the ids in the spec. They're upper-cased, and any other character becomes `_`.

| Object | Pattern | Example |
|---|---|---|
| file | `FILE.<INSTRUMENT>.V<VERSION>` | `FILE.DAILY_CHECKIN.V1_0_0` |
| study | `ST.<INSTRUMENT>` | `ST.DAILY_CHECKIN` |
| metadata version | `MDV.<INSTRUMENT>.V<VERSION>` | `MDV.DAILY_CHECKIN.V1_0_0` |
| study event | `SE.<INSTRUMENT>` | `SE.DAILY_CHECKIN` |
| form | `F.<INSTRUMENT>` | `F.DAILY_CHECKIN` |
| item group | `IG.<INSTRUMENT>.<GROUP>` | `IG.DAILY_CHECKIN.SLEEP` |
| item, score | `I.<INSTRUMENT>.<ITEM>` | `I.DAILY_CHECKIN.LOW_MOOD` |
| code list | `CL.<INSTRUMENT>.<LIST>` | `CL.DAILY_CHECKIN.AGREEMENT4` |
| condition | `COND.<INSTRUMENT>.<ITEM>` | `COND.DAILY_CHECKIN.TALKED` |
| method (score) | `MT.<INSTRUMENT>.<SCORE>` | `MT.DAILY_CHECKIN.STRAIN` |
| unit | `MU.<UNIT>` | `MU.H` |

The OIDs stay stable as long as the ids stay stable, so **never rename an id whose meaning stays the same**. If the meaning changes, use a new id.

## Numeric

Dotted numbers (ISO/IEC 9834) below a root arc **you control**:

- your organisation's IANA Private Enterprise Number, e.g. `1.3.6.1.4.1.<PEN>.<your sub-arc>`, or
- a `2.25.<UUID as integer>` arc, which needs no registration (`python -c "import uuid; print('2.25.%d' % uuid.uuid4().int)"`).

Never use an arc that belongs to someone else, such as a former employer or a hospital. Start a registry with `--oid-root`. From then on the lock file (`<spec>.oids.json`) decides, and a different root is refused.

```
<root>
└── <form>                     counter below the root (1, 2, …)
    ├── 0                      reserved: objects of the form as a whole
    │   ├── 1                  study
    │   ├── 2.<n>              metadata versions (one per instrument version)
    │   ├── 3.<n>              code lists
    │   ├── 4.<n>              conditions (enable_when)
    │   ├── 5.<n>              measurement units
    │   ├── 6.<n>              methods (score computations)
    │   │   └── 0.<n>          computed score items
    │   └── 7.1                study event
    └── <group>                counter below the form (1, 2, …)
        └── <item>             counter below the group (1, 2, …)
```

The file OID is `<metadata version>.0`.

### Rules of the lock file

- `assigned`: semantic key → OID, e.g. `"item:low_mood": "2.25.7.1.2.2"`.
- An object that already has an OID keeps it, even if it moves to another group or another position.
- `retired`: objects that are no longer in the spec. Their numbers are **never reused**. If the object comes back, it gets its old OID again.
- `next`: the next free number below each parent. It only ever grows.
- Metadata versions of earlier releases stay assigned; they are history.

Commit the lock file together with the spec.

## Design choices

The numeric scheme follows the ODM object hierarchy: file, study and metadata version below the form, and then form → item group → item → code list. Three choices keep the OIDs stable:

- The root is configurable, so every organisation uses an arc it controls.
- Numbers come from a persistent registry (the lock file), not from in-memory counters. Counters that restart with every run would give the same form different OIDs on different days.
- Code lists hang below the form, so items can share them.
