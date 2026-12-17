# SQL Validation & Reconciliation Checks
**Project:** Integrated School Management System (ISMS)  
**Author:** Brinda Marimuthu  
**Schema Script:** `education-dbms.sql` | **ER Diagram:** `ERDiagram-school-dbms.png`

## 1. Control Verification Matrix

| Check ID | Table / Module | Validation Rule | Expected Result |
| :--- | :--- | :--- | :--- |
| `VAL-01` | `Admission` | Smart Student ID format (`YYYY` + roll sequence, e.g., `20250010`) is unique and non-null | `0` duplicates or nulls |
| `VAL-02` | `Fees Status` | `"No Cash"` policy: every `Paid` row has a non-null digital payment method and unique transaction ID | `0` cash or unreferenced `Paid` rows |
| `VAL-03` | Expenses | Every expense has a unique serial number and Principal sanction flag prior to reporting | `0` duplicate serial numbers or unsanctioned totals |
| `VAL-04` | `Staff` + `Salary` | `Gross Salary` minus slab tax liability equals `Net Pay` across all joined staff records | `0` variance rows |
| `VAL-05` | `Bus` | Route assignments and driver/conductor licensing populated across all `16` vehicles | `16` distinct vehicle records |
| `VAL-06` | `HY/Annual Results` | Every result row links to a valid `Admission` record and passes the 4-tier sign-off chain | `0` orphan student marks |

## 2. Reusable SQL Audit Templates
Adjust table and column names below to match your local `education-dbms.sql` definitions before execution:

```sql
-- VAL-01: Check duplicate or malformed smart Student IDs (e.g., 20250010)
SELECT student_id, COUNT(*) AS row_count
FROM admission
GROUP BY student_id
HAVING COUNT(*) > 1 OR student_id IS NULL;

-- VAL-02: Enforce "No Cash" policy on Paid fee records
SELECT student_id, fee_month, payment_method, transaction_id
FROM fees_status
WHERE fee_status = 'Paid'
  AND (payment_method = 'Cash' OR payment_method IS NULL OR transaction_id IS NULL);

-- VAL-04: Reconcile Staff and Salary Net Pay calculation
SELECT s.staff_id, s.role_name, sal.gross_salary, sal.tax_amount, sal.net_pay
FROM staff s
JOIN salary sal ON s.staff_id = sal.staff_id
WHERE ROUND(sal.gross_salary - sal.tax_amount, 2) <> ROUND(sal.net_pay, 2);

-- VAL-05: Confirm 16-vehicle Bus fleet count and licensing completeness
SELECT COUNT(DISTINCT bus_id) AS total_buses,
       SUM(CASE WHEN driver_license IS NULL OR conductor_license IS NULL THEN 1 ELSE 0 END) AS missing_licenses
FROM bus;
```
