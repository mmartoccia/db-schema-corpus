# Contributing to DB Schema Corpus

## What to contribute

This corpus accepts database schemas from:

- Open source ERP, CRM, and business systems
- Public government data models (sanitized)
- Reference implementations with representative enterprise structure
- Schema analysis scripts and tooling

## Requirements

### For schema files

- Format: `.sql` (preferred), `.pgsql`, `.mysql`, or `.sqlite`
- Named descriptively: `{system}-{version}-{description}.sql`
- Example: `odoo-17-core-accounts.sql`, `suitecrm-7.14-schema.sql`
- No production or real-world sensitive data
- No credentials, connection strings, or secrets

### For each schema, include METADATA.yaml

```yaml
system: Name of the originating system
version: Version or version range the schema represents
database_platform: PostgreSQL | MySQL | Oracle | SQLite | DB2 | Other
description: >-
  Brief description of what this schema covers, including
  number of tables, primary domains, and any structural notes
provenance: >-
  Source of the schema (e.g., "Extracted from open source release",
  "Reverse-engineered from public documentation", "Derived from sample data")
license: SPDX license identifier (e.g., MIT, GPL-3.0, CC-BY-SA-4.0)
tables_count: Approximate number of tables
domains: List of functional domains represented (e.g., [finance, hr, crm])
notes: Optional additional notes
```

### What not to include

- No proprietary or closed-source schemas
- No real patient, personnel, financial, or national security data
- No credentials, secrets, or connection strings in any form
- No compiled binaries

## Submission process

1. Fork the repository
2. Add schema files in the appropriate directory
3. Add `METADATA.yaml` alongside each schema or schema group
4. Submit a pull request with a clear description of what's included and why

## Verification

Before submitting:

- Run schema files against a local instance of the target database to confirm validity
- Confirm no credentials or real data are present
- Verify `METADATA.yaml` fields are complete

## Questions

Open an issue to discuss before starting a large contribution.
