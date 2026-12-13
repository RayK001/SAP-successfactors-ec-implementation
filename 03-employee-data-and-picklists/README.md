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
```
When an HR manager opens SAP SuccessFactors and clicks "Hire New Employee," they see input boxes on a webpage. SAP generates those boxes by reading an XML configuration file called the Succession Data Model.


```<hris-element id="jobInfo">```

This is A container box (called a portlet or card) on the employee's profile page.

<label>Job Information</label> tells SAP what title to print at the top of that card on the screen.

```<hris-field id="company" visibility="both" required="true">```

This is One single input box inside that card.

id="company": The internal database name SAP uses to save the data.

visibility="both": Means users can both view and edit this box (if it were "view", it would be read-only; "none" hides it completely).

required="true": Puts a red asterisk (*) next to the box so HR cannot save the form if this field is left blank.

<label>Legal Entity</label>: The human-friendly text displayed next to the box on the webpage.

 ```<picklist id="employmentType"/>```

Turns that input box into a dropdown menu instead of a blank text box, pulling choices from the employmentType list you created earlier (Full-Time, Part-Time, Working Student).

```required="false" (on probation-period-end-date)```
Makes the box optional so HR can save the form even if the field is empty (or while waiting for an automated rule to fill it in).

## NOTE

Today's SAP lets you edit many of these settings using point-and-click menus in Manage Business Configuration (BCUI), which automatically updates this exact XML file in the background.
