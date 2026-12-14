# 05 - User Acceptance Testing (UAT) & Cutover Plan

## Overview
Following **SAP Activate Best Practices**, all configurations must be validated through structured **User Acceptance Testing (UAT)** before executing the **Cutover Plan** to move **NordTech GmbH** into the Production environment.

---

## 1. User Acceptance Testing (UAT) Script

| Test ID | Test Scenario | Test Role | Steps to Execute | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-01** | **New Hire & Probation Rule** | `HR Business Partner` | Hire a full-time employee in `DE01` starting `2026-10-01`. | Employee record saves; `Probation End Date` auto-populates to `2027-04-01` (`+6 months`). | Pass |
| **UAT-02** | **Division-Department Filtering** | `HR Business Partner` | Select Division `DIV_ENG` during job assignment. | Department dropdown only displays `DEPT_CLOUD` and `DEPT_DATA`. | Pass |
| **UAT-03** | **Job Change Workflow Trigger** | `Line Manager` | Change a direct report's `Weekly Working Hours` from `40.0` to `32.0` and submit. | Change does not apply immediately; approval request routes to `HR Business Partner`. | Pass |
| **UAT-04** | **RBP Data Privacy Check** | `Line Manager` | Search for a direct report and attempt to view `compInfo` (Salary); search for an employee in another department. | Salary portlet is hidden; employees outside direct team are not visible. | Pass |
| **UAT-05** | **Employee Self-Service (ESS)** | `Employee` | Log in as a regular employee and update home address. | Address updates successfully; `jobInfo` fields remain read-only. | Pass |

---

## 2. Cutover to Production Checklist (Go-Live Sequence)

In SAP SuccessFactors, data must be loaded in strict dependency order (structure first, people second, managers third):

| Step | Phase | Task Description | Owner | Dependency |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Freeze** | Freeze all HR changes in legacy Excel trackers 48 hours prior to cutover. | HR Lead | None |
| **02** | **Foundation Data** | Import Legal Entity (`DE01`), Divisions, Departments, Locations, and Cost Centers into Production. | SF Consultant | Step 01 |
| **03** | **Picklists & XML** | Migrate validated Picklists, Succession Data Model XML, and Business Rules from Test to Production. | SF Consultant | Step 02 |
| **04** | **Employee Import** | Import core employee biographical (`personalInfo`) and job (`jobInfo`) data via CSV templates. | SF Consultant / HRIS | Step 03 |
| **05** | **Manager Hierarchy** | Run second `jobInfo` import to link `manager-id` relationships now that all user IDs exist. | SF Consultant | Step 04 |
| **06** | **Security (RBP)** | Activate Role-Based Permission roles and verify admin/manager access. | System Admin | Step 05 |
| **07** | **Go-Live & Hypercare** | Send welcome activation emails to employees and begin 2-week post-go-live support (*Hypercare*). | HR & Consultant | Step 06 |

---

## Key SAP Best Practice Applied
* **Two-Pass Employee Data Load (Steps 04 & 05):** You cannot assign a manager to an employee if the manager's user account hasn't been created yet. Loading employee accounts first and manager relationships second prevents import errors during cutover.}
