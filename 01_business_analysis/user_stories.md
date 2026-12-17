# Agile User Stories & Acceptance Criteria
**Project:** Integrated School Management System (ISMS)  
**Author:** Brinda Marimuthu  
**Related BRD:** `01_business_analysis/BRD_school_management.md`

## US-01: Smart Student ID Enrollment & House Assignment
**As a** School Registrar,  
**I want** each admitted student assigned a unique encoded Student ID (such as `20250010` encoding admission year and roll sequence) alongside House assignment,  
**So that** academic, fee, and health records tie back to one unambiguous student profile.

**Acceptance Criteria:**
- **Given** a new student record is inserted into `Admission`, **When** the primary key and unique constraint run, **Then** duplicate or null Student IDs are rejected.
- **Given** a student is enrolled across multiple modules (`Fees Status`, `HY/Annual Results`, `Health Checkup`), **When** tables are joined on Student ID, **Then** zero orphan child records exist.

## US-02: 12-Month No-Cash Fee Reconciliation
**As a** Finance Officer,  
**I want** student fees tracked across 12 months with digital payment methods and unique transaction IDs only,  
**So that** `Paid` and `Unpaid` statuses update reliably via SQL `CASE` logic with a full audit trail.

**Acceptance Criteria:**
- **Given** a fee payment is recorded in `Fees Status`, **When** the payment method is digital and carries a unique transaction ID, **Then** `CASE` logic marks the month `Paid`.
- **Given** a payment row attempts to record `Cash` or omits a transaction ID, **Then** pre-reporting audit check `VAL-02` flags the record before reconciliation sign-off.

## US-03: Automated Payroll Tax Slabs & Sanctioned Expenses
**As a** Finance Officer reporting to the Principal,  
**I want** `Salary` joined with `Staff` to compute `Gross Salary`, slab-based tax liability, and `Net Pay`, and every expense assigned a unique serial number with Principal sanctioning,  
**So that** monthly payroll and `SUM()` departmental expense reports remain audit-ready.

**Acceptance Criteria:**
- **Given** `Staff` (`PRT`, `TGT`, `PGT`, `Librarians`, `Finance Officers`, `Medical Staff`) and `Salary` are joined, **When** payroll calculation runs, **Then** `Gross Salary - Tax = Net Pay` with zero rounding variance.
- **Given** a departmental expense lacks a unique serial number or Principal sanction flag, **Then** it is held out of sanctioned expense totals.

## US-04: Four-Tier Result Tabulation & Ranking
**As an** Examination Officer,  
**I want** marks routed sequentially from Subject Teachers → Class Teachers → Headmasters → Examination Officers before computing `AVG()` class rankings,  
**So that** `HY/Annual Results` reflect verified scores at every stage.

**Acceptance Criteria:**
- **Given** marks are submitted for an exam cycle, **When** all four review tiers complete sign-off, **Then** `AVG()` class rankings publish against valid `Admission` Student IDs.

## US-05: 16-Vehicle Fleet & Student Health Tracking
**As an** Operations or Medical Staff Member,  
**I want** route and driver/conductor licensing tracked for all `16` buses in `Bus`, and student `BP`, `Temperature`, and sports metrics stored in `Health Checkup`,  
**So that** safety compliance and longitudinal student wellness records stay current.

**Acceptance Criteria:**
- **Given** fleet records are audited via `VAL-05`, **When** distinct vehicle IDs are counted, **Then** all `16` vehicles return active route and licensing details.
