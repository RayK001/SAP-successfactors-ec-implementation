# 02 - Company Structure & Foundation Objects

## Overview
In SAP SuccessFactors Employee Central, **Foundation Objects (FO)** and **MDF Objects** 
define the organizational structure, physical locations, and financial cost centers of
**NordTech GmbH** before employee records are created.

---

## 1. Organizational Hierarchy Diagram


[Legal Entity] NordTech GmbH (DE01)
 ├── [Division] Product & Engineering (DIV_ENG)
 │    ├── [Department] Cloud Platform Engineering (DEPT_CLOUD)
 │    └── [Department] AI & Data Quality (DEPT_DATA)
 └── [Division] Corporate Operations (DIV_OPS)
      ├── [Department] People & Culture / HR (DEPT_HR)
      └── [Department] Finance & Legal (DEPT_FIN)

### Notice One Important Detail at the Bottom
Look at the **Associations** note at the end: in real SAP SuccessFactors projects,
linking **Department -> Division** so the dropdown filters automatically is one of the first technical things you configure.
Mentioning that shows real consulting knowledge!

## NOTE
Associations (Parent-Child Links): Departments are linked to Divisions, and Divisions are linked to the Legal Entity (DE01). 
When HR selects DIV_ENG during a new hire, the system automatically filters the Department dropdown to only show DEPT_CLOUD 
and DEPT_DATA.
