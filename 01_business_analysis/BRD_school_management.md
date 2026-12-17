# Business Requirements Document (BRD)
**Project:** Integrated School Management System (ISMS) Relational Database  
**Author:** Brinda Marimuthu  
**Core Deliverables:** `education-dbms.sql` | `ERDiagram-school-dbms.png`

## 1. Business Problem & Objective
Multi-department K-12 schools frequently manage admissions, 12-month fee collection, staff payroll, expenses, transport, and student health checkups in disconnected spreadsheets. That creates reconciliation errors, weak approval trails, and manual grade tabulation.

**Objective:** Design a normalized relational database (`education-dbms.sql`) with clear entity relationships (`ERDiagram-school-dbms.png`), automated SQL financial rules, and role-based reporting workflows.

## 2. Scope
* **In Scope:** Staff hierarchy (`PRT`, `TGT`, `PGT`, Librarians, Finance Officers, Medical Staff), automated payroll calculation, 12-month student fee tracking under a `"No Cash"` policy, sanctioned expense logging, `Admission` records with encoded Student IDs, `HY/Annual Results` tabulation, 16-vehicle `Bus` fleet management, and `Health Checkup` / sports tracking.
* **Out of Scope:** Front-end web/mobile screens, live payment-gateway settlement, and external payroll tax filing.

## 3. Stakeholders & End Users
* **Principal, Vice-Principal, and Registrar:** Oversee reporting lines and sanction school expenses.
* **Finance Officers:** Reconcile 12-month digital fee payments and monthly payroll calculations.
* **Subject Teachers, Class Teachers, Headmasters, and Examination Officers:** Enter and review marks across the result workflow.
* **Transport & Medical Staff:** Maintain route/licensing details across 16 buses and student checkup metrics (`BP`, `Temperature`).

## 4. Business & Functional Requirements
* **BR-01 (Organizational Hierarchy):** Model Teaching (`PRT`, `TGT`, `PGT`) and Non-Teaching roles (`Librarians`, `Finance Officers`, `Medical Staff`) with reporting lines to the Principal, Vice-Principal, or Registrar.
* **BR-02 (Automated Payroll):** Calculate Gross Salary, income-slab tax liabilities, and Net Pay inside the `Salary` table using SQL logic (`CASE` statements and joins to `Staff`).
* **BR-03 (No-Cash Fee Reconciliation):** Track student fees across 12 months in `Fees Status` using digital payment methods and transaction IDs only, automating `Paid`/`Unpaid` status via `CASE` logic.
* **BR-04 (Sanctioned Expense Controls):** Assign a unique serial number to every expense record and require Principal sanctioning prior to approval.
* **BR-05 (Smart Student IDs & Results Flow):** Encode admission year and roll sequence inside Student IDs (e.g., `20250010`) and route marks from Subject Teachers → Class Teachers → Headmasters → Examination Officers.
* **BR-06 (Fleet & Health Tracking):** Track routes plus driver/conductor licensing for 16 vehicles in `Bus`, and record student `BP`, `Temperature`, and sports metrics over time in `Health Checkup`.

## 5. Non-Functional Requirements
* **NFR-01 (Referential Integrity):** Enforce primary keys, foreign keys, and unique constraints across related tables.
* **NFR-02 (Auditability):** Require transaction IDs on all fee payments and unique serial numbers on all expenses.
* **NFR-03 (Privacy):** Use synthetic student/staff data in public repository scripts and diagrams.
