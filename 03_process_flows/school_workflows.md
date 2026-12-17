# As-Is vs. To-Be Process Workflows
**Project:** Integrated School Management System (ISMS)  
**Author:** Brinda Marimuthu  
**Schema Script:** `education-dbms.sql` | **ER Diagram:** `ERDiagram-school-dbms.png`

## 1. As-Is Process (Disconnected Spreadsheets)
When admissions, fees, expenses, and exam marks live in separate files, Finance Officers reconcile payments manually and grade sheets pass back and forth without a single audit trail.

```mermaid
flowchart LR
    A[Separate Department Files<br/>Admissions, Fees, Payroll, Exams] --> B[Manual Cash / Receipt<br/>and Expense Tracking]
    B --> C[Spreadsheet Mark Sheets<br/>Passed Between Staff]
    C --> D[Delayed Reconciliation &<br/>Weak Approval Visibility]
```

## 2. To-Be Process (Database-Driven Controls & Sign-Off Chain)
`education-dbms.sql` links every record back to the smart Student ID (e.g., `20250010`) or Staff ID, enforces `"No Cash"` digital fee trails and Principal-sanctioned expenses, and standardizes the four-step result workflow.

```mermaid
flowchart TD
    A[Admission Record Created<br/>Smart Student ID e.g. 20250010] --> B[Fees Status: 12-Month Tracking<br/>Digital Payment + Transaction ID Only]
    B --> C{SQL CASE Check}
    C -->|Transaction Logged| D[Status: Paid]
    C -->|Missing Payment| E[Status: Unpaid]

    F[Department Expense Logged<br/>Unique Serial Number] --> G{Principal Sanctioned?}
    G -->|Yes| H[Approved for SUM Expense Report]
    G -->|No| I[Hold Pending Approval]

    J[Subject Teachers Enter Marks] --> K[Class Teachers Review]
    K --> L[Headmasters Verify]
    L --> M[Examination Officers Finalize<br/>HY/Annual Results & AVG Ranking]
```

## 3. Role Handoff Summary
* **Finance Officers:** Monitor 12-month `Fees Status` (`Paid`/`Unpaid` via `CASE`), `Staff` + `Salary` tax-slab payroll calculations, and serialized expense logs.
* **Principal, Vice-Principal, and Registrar:** Oversee Teaching (`PRT`, `TGT`, `PGT`) and Non-Teaching (`Librarians`, `Finance Officers`, `Medical Staff`) reporting lines and sanction expenses.
* **Academic Review Chain:** Moves marks sequentially from Subject Teachers → Class Teachers → Headmasters → Examination Officers before ranking.
* **Operations Staff:** Maintain routes and driver/conductor licensing across `16` vehicles in `Bus` plus `BP`, `Temperature`, and sports tracking in `Health Checkup`.
