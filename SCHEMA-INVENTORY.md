# Schema Inventory
## Complete listing of all schemas in the db-schema-corpus

**Corpus:** db-schema-corpus  
**Generated:** 2026-04-08  
**Purpose:** Reference for AI-assisted database modernization research

---

## Inventory Table

| File | Source System | Platform | SQL Dialect | Lines | Est. Tables | Est. SPs/Triggers | Complexity | Disposition |
|------|-------------|----------|-------------|-------|-------------|-------------------|------------|-------------|
| `erp/northwind-postgresql.sql` | Microsoft Northwind (sample) | PostgreSQL | Standard SQL | 3,912 | 14 | 0 | Low | Refactor |
| `erp/odoo-base-data.sql` | Odoo 17 core | PostgreSQL | PostgreSQL | 140 | ~20 | 0 | Low | Refactor |
| `erp/odoo-neutralize.sql` | Odoo 17 core | PostgreSQL | PostgreSQL | 29 | — | 0 | Low | Refactor |
| `oracle/peoplesoft-stored-procedures/ps_job_data_view.sql` | PeopleSoft (Oracle docker) | Oracle | Oracle SQL | 93 | ~5 | 0 | Medium | API-Wrap |
| `oracle/peoplesoft-stored-procedures/ps_personal_data_view.sql` | PeopleSoft (Oracle docker) | Oracle | Oracle SQL | 58 | ~3 | 0 | Medium | API-Wrap |
| `oracle/peoplesoft-stored-procedures/ps_job_delete_trigger.sql` | PeopleSoft (Oracle docker) | Oracle | Oracle PL/SQL | 38 | — | 1 trigger | Medium | API-Wrap |
| `oracle/peoplesoft-stored-procedures/ps_personalData_delete_trigger.sql` | PeopleSoft (Oracle docker) | Oracle | Oracle PL/SQL | 38 | — | 1 trigger | Medium | API-Wrap |
| `oracle/peoplesoft-stored-procedures/ps_userprofile_delete_trigger.sql` | PeopleSoft (Oracle docker) | Oracle | Oracle PL/SQL | 38 | — | 1 trigger | Medium | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_hrms_schema_pkg.pck` | Oracle EBS HRMS | Oracle | Oracle PL/SQL | 1,230 | ~50 | 1 large package | High | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_employee_wrapper.pck` | Oracle EBS HRMS | Oracle | Oracle PL/SQL | 1,100 | — | 1 package | High | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_employee_address_wrapper.pck` | Oracle EBS HRMS | Oracle | Oracle PL/SQL | 181 | — | 1 package | High | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_fnd_global.pck` | Oracle EBS FND | Oracle | Oracle PL/SQL | ~200+ | — | 1 package | High | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_types.pck` | Oracle EBS | Oracle | Oracle PL/SQL | ~100+ | — | 1 package | High | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_hrms_user.sql` | Oracle EBS HRMS | Oracle | Oracle DDL | 22 | ~5 | 0 | Medium | API-Wrap |
| `oracle/oracle-ebs-scripts/ebs_hrms_grants.sql` | Oracle EBS HRMS | Oracle | Oracle DDL | 95 | — | 0 | Medium | API-Wrap |

**Totals:** 15 files, ~6,100+ lines, ~100+ estimated tables, ~5 PL/SQL packages + 3 triggers

---

## By Platform

### PostgreSQL (3 files, ~4,081 lines)
- `erp/northwind-postgresql.sql` — Low complexity, Refactor
- `erp/odoo-base-data.sql` — Low complexity, Refactor
- `erp/odoo-neutralize.sql` — Low complexity, Refactor

### Oracle (12 files, ~2,000+ lines)
- PeopleSoft views/triggers — Medium complexity, API-Wrap
- Oracle EBS PL/SQL packages — High complexity, API-Wrap
- Oracle EBS DDL — Medium complexity, API-Wrap

---

## By Disposition

### REFACTOR (3 files)
PostgreSQL schemas with clean, standard SQL. Direct migration viable.

- `erp/northwind-postgresql.sql`
- `erp/odoo-base-data.sql`
- `erp/odoo-neutralize.sql`

### API-WRAP (12 files)
Oracle/PeopleSoft with proprietary PL/SQL. Direct migration not practical.

- All `oracle/peoplesoft-stored-procedures/` files
- All `oracle/oracle-ebs-scripts/` files

---

## Complexity Distribution

| Complexity | Count | Files |
|------------|-------|-------|
| Low (1/5) | 3 | northwind, odoo-base-data, odoo-neutralize |
| Medium (2-3/5) | 5 | All PeopleSoft files, EBS DDL |
| High (4-5/5) | 5+ | Oracle EBS PL/SQL packages |

---

## Corpus Coverage Gaps

The current corpus covers:
- ✅ ERP reference (Northwind, Odoo)
- ✅ Oracle EBS HRMS PL/SQL
- ✅ PeopleSoft identity management
- ✅ PostgreSQL and Oracle dialects

The corpus does NOT yet include:
- ❌ DB2 / COBOL copybook schemas (most representative of FAA legacy)
- ❌ VSAM / IMS flat file structures
- ❌ SAP schemas
- ❌ Real federal agency database schemas
- ❌ Large-scale ERP schemas (full Oracle EBS, full SAP)

**To fill gaps:** Pull from BAH internal FAA-adjacent dev/sandbox environments via SchemaCrawler, or add public COBOL/DB2 samples from federal open-source repositories.

---

*For detailed analysis of each schema, see `DATABASE-MODERNIZATION-GUIDE.md`*
