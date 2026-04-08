# Database Modernization Guide
## Reference corpus analysis and disposition guidance

**Purpose:** Analyze the schemas in this corpus to identify modernization patterns, complexity signals, and recommended disposition strategies for AI-assisted database modernization.

---

## Schema Inventory Summary

| Schema | Source | Platform | Lines | Tables (est.) | Complexity | Disposition |
|--------|--------|----------|-------|---------------|------------|-------------|
| `erp/northwind-postgresql.sql` | Microsoft Northwind (PostgreSQL port) | PostgreSQL | 3,912 | 14 | Low (1/5) | Refactor |
| `erp/odoo-base-data.sql` | Odoo 17 core | PostgreSQL | 140 | ~20 | Medium (2/5) | Refactor |
| `erp/odoo-neutralize.sql` | Odoo 17 core | PostgreSQL | 29 | — | Low (1/5) | Refactor |
| `oracle/peoplesoft-stored-procedures/*.sql` | Oracle docker-images (PeopleSoft) | Oracle | 265 | ~15 | Medium (3/5) | API-Wrap |
| `oracle/oracle-ebs-scripts/*.pck` | Oracle EBS HRMS PL/SQL | Oracle | 2,600+ | ~50 | High (4/5) | API-Wrap |
| `oracle/oracle-ebs-scripts/*.sql` | Oracle EBS HRMS | Oracle | 139 | ~10 | Medium (3/5) | API-Wrap |

---

## Analysis by Schema

### Northwind PostgreSQL (`erp/northwind-postgresql.sql`)

**What it is:** Classic 14-table ERP reference schema covering customers, orders, employees, products, suppliers, and related business entities. PostgreSQL port of Microsoft's original Northwind sample.

**Complexity signals:**
- 14 tables with well-defined foreign key relationships
- Standard business data model — no exotic features
- PostgreSQL dialect with standard DDL
- No stored procedures, triggers, or complex PL/pgSQL
- Views and indexes present but straightforward

**Disposition: REFACTOR**
- Clean, well-structured schema
- Modernization path: direct migration to cloud PostgreSQL or equivalent
- Low risk — no proprietary Oracle/DB2 extensions
- Estimated effort: Low
- Recommendation: Migrate as-is with minor dialect adjustments

**Modernization notes:**
- Standard relational model maps directly to modern ORM frameworks
- Consider partitioning for large tables (Orders, OrderDetails) at scale
- JSON column addition for flexible attributes possible without full refactor

---

### Odoo Core Base Schemas (`erp/odoo-*.sql`)

**What it is:** Odoo 17 ERP core base data and database neutralize scripts. Odoo is a modular ERP with 10,000+ tables at full deployment; these represent the core base model.

**Complexity signals:**
- Uses PostgreSQL with Odoo-specific conventions
- `res_users`, `ir_model`, `res_partner` — standard Odoo base tables
- Moderate complexity due to Odoo ORM conventions
- `neutralize.sql` is a safety/backup script — not a full schema

**Disposition: REFACTOR**
- Well-documented open source schema with large community
- Clear modernization path: Odoo SaaS or self-hosted upgrade
- Medium complexity — ORM layer adds abstraction
- Estimated effort: Low-Medium
- Recommendation: Consider Odoo SaaS or documented upgrade path

**Modernization notes:**
- Odoo's modular architecture means base schema changes with each version
- Upgrade path is well-documented by Odoo community
- API-wrapping Odoo functionality is straightforward via XML-RPC or JSON-RPC

---

### PeopleSoft Identity Scripts (`oracle/peoplesoft-stored-procedures/`)

**What it is:** PeopleSoft identity management views and triggers from Oracle's official docker-images repository. Cover employee data, job data, and user profile management.

**Complexity signals:**
- Oracle SQL with PeopleSoft-specific conventions
- Triggers present: `ps_job_delete_trigger`, `ps_personalData_delete_trigger`
- Views with business logic embedded in SQL
- Moderate complexity from PeopleSoft-specific naming and structure

**Disposition: API-WRAP**
- PeopleSoft is a mature, stable system — retirement not realistic in short term
- API-wrapping exposes functionality without migrating the underlying DB
- Triggers indicate active audit/trail logic — must preserve in wrapper
- Estimated effort: Medium
- Recommendation: Wrap with REST/GraphQL API layer, do not attempt direct migration

**Modernization notes:**
- PeopleSoft has extensive API capabilities via Integration Broker
- Trigger-based audit logic should be replicated in API middleware
- Consider Oracle REST Data Services for API layer
- Identity data (PSOPRDEFN, PSROLEUSER) is highly sensitive — access controls must translate

---

### Oracle EBS HRMS PL/SQL Packages (`oracle/oracle-ebs-scripts/`)

**What it is:** Oracle E-Business Suite HRMS PL/SQL packages from Oracle's official docker-images repository. Includes core HRMS package, employee wrappers, FND_GLOBAL utilities, and type definitions.

**Complexity signals:**
- **ebs_hrms_schema_pkg.pck (1,230 lines):** Core HRMS package with extensive PL/SQL logic — highest complexity
- **ebs_employee_wrapper.pck (1,100 lines):** Employee API with business logic
- **ebs_employee_address_wrapper.pck (181 lines):** Address management wrapper
- **ebs_fnd_global.pck:** Oracle FND_GLOBAL utilities — proprietary Oracle APIs
- **ebs_types.pck:** Type definitions for API contracts
- **ebs_hrms_user.sql + grants:** User provisioning DDL
- Complex PL/SQL with: cursors, exception handling, dynamic SQL, ref cursors, Oracle-specific features

**Disposition: API-WRAP**
- Oracle EBS is mission-critical and cannot be refactored directly
- COBOL/PL/SQL business logic must be preserved in API layer
- FND_GLOBAL and other Oracle-proprietary constructs cannot be directly migrated
- Estimated effort: High
- Recommendation: Oracle API Gateway + REST wrapper, preserve PL/SQL as service layer

**Modernization notes:**
- Oracle EBS has extensive web service capabilities (SOA Gateway)
- Consider Oracle Integration Cloud for API orchestration
- HRMS data model is massive (~500+ tables) — full migration not practical
- Identity management (SSO, LDAP integration) should be preserved during wrap
- Consent gates required before any production DB changes from PL/SQL wrappers

---

## Common Patterns Across Corpus

### Patterns Representing Modernization Risk

| Pattern | Example In Corpus | Risk Level | Mitigation |
|---------|-----------------|------------|------------|
| Proprietary PL/SQL | Oracle EBS packages | High | API-wrapping, preserve business logic in middleware |
| Trigger-based audit | PeopleSoft triggers | Medium | Replicate in API middleware |
| Complex stored procedures | Oracle EBS HRMS | High | Decompose to API calls + application logic |
| Oracle-specific SQL | All Oracle schemas | Medium | Dialect translation or API abstraction |
| Foreign key complexity | Northwind | Low | Direct migration with FK validation |
| Legacy identity patterns | PeopleSoft, EBS | High | SSO/LDAP bridge, don't migrate credentials |

---

## Disposition Decision Summary

| Disposition | Schema Count | Rationale |
|-------------|-------------|----------|
| **Refactor** | 2 (Northwind, Odoo base) | Clean schemas, standard SQL, direct migration viable |
| **API-Wrap** | 4 (PeopleSoft, Oracle EBS) | Mission-critical, proprietary PL/SQL, no direct migration |
| **Retire** | 0 | None in corpus — assess against real FAA estate |
| **Retain** | 0 | None in corpus — only for truly static, low-value systems |

---

## SQL Dialect Portability Notes

### PostgreSQL → Cloud PostgreSQL/MySQL
- **Northwind:** Near-zero adaptation. Standard SQL, no proprietary extensions.
- **Odoo:** Minor adaptation. Odoo ORM handles cross-database; schema migration documented.

### Oracle → PostgreSQL
- **PeopleSoft / EBS:** Significant adaptation required.
  - PL/SQL → PL/pgSQL (partial compatibility)
  - Packages require decomposition
  - `sysdate` → `now()`, `rownum` → `LIMIT`, `CONNECT BY` → `WITH RECURSIVE`
  - Oracle-specific types (e.g., `REF CURSOR`) need replacement
  - `FND_GLOBAL` equivalents not available in PostgreSQL
- **Recommendation:** Do not attempt Oracle → PostgreSQL migration without significant planning

### General Portability Guidance
- Identify all `ORA-` error codes and Oracle-specific constructs first
- Use automated SQL translation tools as a first pass, then manual review
- Test thoroughly — Oracle and PostgreSQL handle NULLs, transactions, and concurrency differently

---

## Corpus Gaps and Recommendations

### What This Corpus Is Missing (For FAA-Scale Work)
This corpus represents open-source and reference schemas. It does not include:

1. **Real FAA/BAH internal Oracle or DB2 schemas** — need access to dev/sandbox environments
2. **COBOL copybooks and DB2 schemas** — most representative of actual FAA legacy
3. **VSAM/IMS flat-file structures** — common in older federal systems
4. **SAP schemas** — common in large federal ERP deployments
5. **Full Oracle EBS HRMS schema** — only integration scripts included, not full data model

### Recommended Next Steps
1. **Pull from BAH FAA-adjacent sandboxes** using SchemaCrawler
2. **Add COBOL + DB2 copybook samples** from public federal code repositories
3. **Build a federal schema library** covering: grants management, logistics, financial, healthcare domains

---

*Generated from corpus analysis. For disposition decisions on production systems, apply the full Disposition Framework and obtain required approvals.*
