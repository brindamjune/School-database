# School-database

Relational SQL schema paired with Business Analysis documentation for a K-12 school (`16` fleet vehicles, 12-month digital billing, slab-based payroll, and multi-step exam sign-offs).

## Repository Files
- `01_business_analysis/BRD_school_management.md`: Scope, stakeholders, and system rules.
- `01_business_analysis/user_stories.md`: Sprint stories and testable acceptance checks.
- `02_process_flows/school_workflows.md`: Current vs. target Mermaid diagrams.
- `03_data/data_dictionary.md`: Table overview and internal control rules.
- `04_validation/sql_validation_checks.md`: Audit matrix and sample verification queries.
- `education-dbms.sql` and `ERDiagram-school-dbms.png`: Core SQL DDL/DML script and visual schema map.

![Schema Diagram](ERDiagram-school-dbms.png)

## Quick Start
```bash
git clone https://github.com
cd School-database
```
Import `education-dbms.sql` into a local SQL engine, inspect `ERDiagram-school-dbms.png`, and run the audit queries inside `04_validation/sql_validation_checks.md`.
