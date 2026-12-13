# 01 - Discovery and Fit-to-Standard

## What is Fit-to-Standard?
Following **SAP Activate Best Practices**, we compare **NordTech GmbH's** HR requirements against standard SAP SuccessFactors Employee Central features. We only customize when there is a genuine business gap.

---

## Fit-to-Standard Workshop Matrix

| Req ID | Business Requirement | SAP Standard Feature | Status | Solution / Design Decision |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-01** | Track company hierarchy (Legal Entity, Division, Department, Cost Center). | Foundation Objects (FO) & MDF Objects | **FIT** | Use standard SAP Foundation Objects. |
| **REQ-02** | Store employee personal data (Name, Address, Emergency Contact). | Succession Data Model (`personalInfo`, `homeAddress`) | **FIT** | Use standard Employee Central portlets. |
| **REQ-03** | Track job title, manager, location, and employment type. | Job Information (`jobInfo`) portlet | **FIT** | Use standard `jobInfo` fields and standard picklists. |
| **REQ-04** | Require HR approval whenever a manager changes an employee's salary or job title. | Standard Event Reason + Workflow Engine | **FIT** | Configure standard Approval Workflow triggered on `jobInfo`/`compInfo` changes. |
| **REQ-05** | Restrict managers so they only see their own team's data and cannot view salaries. | Role-Based Permissions (RBP) | **FIT** | Create a `Line Manager` RBP role with Target Population = Direct Reports. |
| **REQ-06** | Track whether an employee has a company-issued MacBook & security badge. | No standard field in `jobInfo` | **GAP** | Create a custom MDF Object (`cust_CompanyAssets`) linked to the employee profile. |
| **REQ-07** | Automatically set probation period end date to 6 months after hire date (German labor standard). | Business Rules Engine | **FIT** | Create an `onInit` / `onChange` Business Rule on `jobInfo` (`Hire Date + 6 months`). |

## THE ABOVE 
I am inventing what the fictional client (NordTech GmbH) asks for.

This is to show and tell which business requests work out-of-the-box and which ones need custom configuration.

There is no button inside SAP that checks your client's needs for you. This table is a human decision-making document (usually built in Excel or Confluence)
