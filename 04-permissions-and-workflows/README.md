## NOTE
Once employee data is inside SAP SuccessFactors, you need two safety mechanisms so people don't see private data or make unauthorized changes

## 1. Role-Based Permissions (RBP) — "Who can see and edit what?"
• Permission Role: What actions you can do (e.g., View Job Title, Edit Salary).
• Permission Group: Who gets that role (e.g., All Line Managers, HR Admins in Berlin).
• Target Population: Whose data they are allowed to see (e.g., a Line Manager can only see their direct reports, not the whole company).
## 2. Workflows & Business Rules — "Who has to approve changes?"
• Business Rule: An automatic "If-This-Then-That" trigger. For example: IF a manager changes an employee's job title -> THEN trigger the Promotion Approval Workflow.
• Workflow: The approval chain. For example: Line Manager submits -> HR Business Partner approves -> Change goes live.

# 04 - Role-Based Permissions (RBP), Business Rules & Workflows

## Overview
This document defines data security (**Role-Based Permissions**) and automated approval logic (**Business Rules & Workflows**) for **NordTech GmbH**.

---

## 1. Role-Based Permissions (RBP) Matrix

In SAP SuccessFactors, security follows the **Role + Group + Target Population** model:
* **Permission Role:** Defines *what* actions/fields can be viewed or edited.
* **Permission Group:** Defines *who* holds the role.
* **Target Population:** Defines *whose* records they can access.

| Permission Role | Permission Group (Who) | Target Population (Whose Data) | `personalInfo` Access | `jobInfo` Access | `compInfo` (Salary) Access |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Employee Self-Service (`ESS`)** | All Active Employees | Self Only | View & Edit (Address/Contact) | View Only | View Only |
| **Line Manager (`MSS`)** | Employees with Direct Reports | Direct Reports Only | View Only (Name/Contact) | View & Request Change | **No Access** (Hidden) |
| **HR Business Partner (`HRBP`)** | HR Department (`DEPT_HR`) | All Employees in Legal Entity `DE01` | View & Edit | View & Edit | View & Edit |
| **System Admin (`SF_ADMIN`)** | IT & HRIS Team | All Users | Full Admin Access | Full Admin Access | Full Admin Access |

---

## 2. Business Rules (`Configure Business Rules`)

### Rule 1: Auto-Calculate Probation Period End Date (`RULE_PROBATION_DE`)
* **Business Requirement (`REQ-07`):** Standard German employment contracts include a 6-month probation period (*Probezeit*).
* **Trigger Event:** `onInit` / `onChange` on `jobInfo.start-date` during New Hire.
* **Rule Logic (If / Then):**
  ```text
  IF Job Information.Legal Entity == "DE01" (NordTech GmbH)
     AND Job Information.Employment Type != "Intern"
  THEN
     SET Job Information.Probation End Date = Date Plus Months(Job Information.Start Date, 6)
  ```
  ## NOTE
Key SAP Best Practice Applied
• Principle of Least Privilege: Line Managers cannot view compInfo (compensation/salary) directly unless granted temporary
access during annual compensation cycles, ensuring strict GDPR and German Works Council (Betriebsrat) data privacy compliance.
  
  
