# 03 - Employee Data & Picklists

## Overview
In SAP SuccessFactors Employee Central, employee records are organized into **Portlets (HRIS Elements)** defined by the 
**Succession Data Model**. Standardized dropdown menus are managed via **Picklists** to ensure clean data reporting.

---

## 1. Core Employee Portlets (`Succession Data Model`)

### A. Personal Information (`personalInfo`)
| Field ID | Label | Data Type | Mandatory | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `first-name` | First Name | String | Yes | Standard SAP field |
| `last-name` | Last Name | String | Yes | Standard SAP field |
| `gender` | Gender | Picklist (`gender`) | No | Optional per German AGG compliance |
| `nationality` | Nationality | Picklist (`ISOCountryList`) | Yes | Standard ISO country codes |
| `marital-status` | Marital Status | Picklist (`ecMaritalStatus`) | No | Used for German tax class context |

### B. Job Information (`jobInfo`) – *Effective-Dated*
| Field ID | Label | Data Type | Mandatory | Linked Object / Picklist |
| :--- | :--- | :--- | :--- | :--- |
| `company` | Legal Entity | Foundation Object | Yes | Links to `Company` (`DE01`) |
| `division` | Division | Foundation Object | Yes | Links to `Division` |
| `department` | Department | Foundation Object | Yes | Filtered by selected `Division` |
| `location` | Office Location | Foundation Object | Yes | Links to `Location` |
| `cost-center` | Cost Center | Foundation Object | Yes | Auto-populated from `Department` |
| `manager-id` | Direct Manager | User (`SysUser`) | Yes | Drives approval workflows & org chart |
| `job-title` | Job Title | String | Yes | e.g., *Junior Data Quality Analyst* |
| `employment-type` | Employment Type | Picklist (`employmentType`) | Yes | Full-Time, Part-Time, Working Student |
| `standard-hours` | Weekly Working Hours | Decimal | Yes | e.g., `40.0` (Full-Time) or `20.0` (Working Student) |
| `probation-period-end-date` | Probation End Date | Date | No | Auto-calculated (`Hire Date + 6 Months`) |

---

## 2. Custom Picklist Configuration (`Picklist Center`)

### Picklist ID: `employmentType`
| Option Code | External Code | Label (en_US) | Label (de_DE) | Status |
| :--- | :--- | :--- | :--- | :--- |
| `ET_01` | `FT` | Full-Time | Vollzeit | Active |
| `ET_02` | `PT` | Part-Time | Teilzeit | Active |
| `ET_03` | `WS` | Working Student | Werkstudent | Active |
| `ET_04` | `INT` | Intern | Praktikant | Active |

---

## 3. Sample Succession Data Model XML Snippet
Below is a simplified XML representation of how fields inside the `jobInfo` HRIS element are configured in the **Succession Data Model**:

```xml
<hris-element id="jobInfo">
  <label>Job Information</label>
  <hris-field id="company" visibility="both" required="true">
    <label>Legal Entity</label>
  </hris-field>
  <hris-field id="department" visibility="both" required="true">
    <label>Department</label>
  </hris-field>
  <hris-field id="employment-type" visibility="both" required="true">
    <label>Employment Type</label>
    <picklist id="employmentType"/>
  </hris-field>
  <hris-field id="probation-period-end-date" visibility="both" required="false">
    <label>Probation End Date</label>
  </hris-field>
</hris-element>
