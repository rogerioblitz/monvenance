# forms/

Real instruments live here, as Monvenance specs (`*.yaml`) or as ODM files.

To publish an instrument:

1. Check its licence. Free to use are, for example, PHQ-9 and GAD-7; even then, keep the original wording and cite the source.
2. Add it explicitly to `.gitignore`, e.g. `!forms/phq-9.yaml`, together with its OID lock file if you use numeric OIDs (`!forms/phq-9.oids.json`).
3. Put the licence and source into the spec (`instrument.copyright`).