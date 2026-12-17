# Data Dictionary & Internal Controls Matrix
**Project:** Integrated School Management System (ISMS)  
**Author:** Brinda Marimuthu  
**Schema Script:** `education-dbms.sql` | **ER Diagram:** `ERDiagram-school-dbms.png`

## 1. Core Database Entities

| Table / Module | Domain | Key Attributes & Business Logic | Constraints & Keys |
| :--- | :--- | :--- | :--- |
| `Admission` | Student Admin | Smart Student ID encoding admission year and roll sequence (e.g., `20250010`), student PII, and House assignment | Primary Key on Student ID; unique constraint |
| `HY/Annual Results` | Academics | Subject marks, academic performance, and class rankings (`AVG()`) flowing from Subject Teachers → Class Teachers → Headmasters → Examination Officers | Foreign Key referencing `Admission` |
| `Fees Status` | Finance | 12-month student fee tracking under a strict `"No Cash"` policy using digital payment methods, transaction IDs, and `CASE`-driven `Paid`/`Unpaid` status | Foreign Key referencing `Admission`; unique transaction IDs |
| `Staff` | HR & Access | Teaching (`PRT`, `TGT`, `PGT`) and Non-Teaching (`Librarians`, `Finance Officers`, `Medical Staff`) roles reporting to Principal, Vice-Principal, or Registrar | Primary Key on Staff ID |
| `Salary` | Payroll | Calculated `Gross Salary`, income-slab tax liabilities (`CASE` logic), and `Net Pay` linked to `Staff` | Foreign Key referencing `Staff` |
| Expenses | Finance Controls | Departmental school expenses (`SUM()` reporting) logged with unique serial numbers and Principal sanctioning | Unique serial number constraint |
| `Bus` | Operations | Route assignments plus driver and conductor licensing details across `16` vehicles | Primary Key on vehicle/bus ID |
| `Health Checkup` | Health & Sports | Clinical student visit records (`BP`, `Temperature`) and longitudinal sports performance metrics | Foreign Key referencing `Admission` |

## 2. Internal Controls & Audit Matrix

| Control ID | Process Area | Enforced Database Rule | Risk Mitigated |
| :--- | :--- | :--- | :--- |
| `IC-01` | Fee Collection | Strict `"No Cash"` policy requiring digital payment method and transaction ID | Unrecorded cash receipts and reconciliation gaps |
| `IC-02` | Expense Approval | Unique serial number per expense plus mandatory Principal sanctioning | Duplicate or unauthorized departmental spending |
| `IC-03` | Payroll Accuracy | Calculated `Gross Salary`, income-slab tax liabilities, and `Net Pay` via SQL `CASE` | Manual tax-slab and net-pay calculation errors |
| `IC-04` | Identity Governance | Encoded Student ID format (`YYYY` + roll sequence, e.g., `20250010`) with unique key | Duplicate student profiles across grades |
| `IC-05` | Results Sign-Off | Four-stage review chain: Subject Teacher → Class Teacher → Headmaster → Examination Officer | Unverified mark edits before report card release |
