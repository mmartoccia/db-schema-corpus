# Database Schema Corpus

A public reference corpus of database schemas for legacy modernization research — ERP, CRM, federal, and enterprise database systems.

> This corpus supports AI-assisted database schema analysis, dependency mapping, migration strategy development, and transformation tooling. Schemas are organized by domain and platform.

## Corpus Structure

```
db-schema-corpus/
├── erp/                 # ERP systems
│   ├── odoo/
│   ├── erpnext/
│   └── ofbiz/
├── crm/                 # CRM systems
│   └── suitecrm/
├── federal/             # Federal / government-adjacent schemas
│   └── usagov-sample/
├── utilities/           # Schema analysis and reverse-engineering tools
│   ├── schemacrawler/
│   └── analysis/
├── README.md
└── CONTRIBUTING.md
```

## Purpose

This corpus exists to:

1. **Provide reference schemas** for AI systems learning database modernization patterns
2. **Support tooling development** — schema analysis, dependency mapping, transformation
3. **Accelerate discovery** — establish baseline understanding of common enterprise DB structures
4. **Enable benchmarking** — measure analysis and transformation quality across schema types

## Adding Schemas

See `CONTRIBUTING.md` for schema submission guidelines. All schemas must be:

- From open source or publicly available systems
- Sanitized of sensitive data before inclusion
- Accompanied by a `METADATA.yaml` file with system provenance, version, and relevant notes

## Domains Represented

| Domain | Systems | Database |
|--------|---------|----------|
| ERP | Odoo, ERPNext, Apache OFBiz | PostgreSQL, MySQL |
| CRM | SuiteCRM | MySQL |
| Federal | Sample U.S. government data models | PostgreSQL, SQLite |
| Utilities | SchemaCrawler, analysis scripts | Various |

## Status

Active development — schemas and tooling being added incrementally.

## Related

- [BAH-modernization-corpus](https://github.com/BAH-demo/BAH-modernization-corpus) — Code modernization reference corpus
