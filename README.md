# HEALTHCARE DATA ANALYSIS USING SQL
Patient Demographics, Medical Encounters, Insurance Costs & Procedures Analysis

Massachusetts General Hospital — Synthetic Patient Dataset (2011–2022)

**Table of Contents**
- [Project Overview](https://github.com/OluwaseunOkundalaye/Hospital-Analysis#project-overview)
- Dataset Overview
- Database Structure & Relationships
- Data Quality Assessment
- Data Cleaning & Error Correction
- Feature Engineering
- Patient Demographic Analysis
- Medical Encounter Analysis
- Insurance & Financial Analysis
- Medical Procedure Analysis
- Key Findings & Insights
- Recommendations
- Conclusion

## PROJECT OVERVIEW

**Project Background**

This project analyzes a synthetic healthcare dataset of approximately 1,000 Massachusetts General Hospital patients from 2011–2022, covering demographics, medical encounters, insurance, and procedures.

**Project Purpose**

To use SQL to assess healthcare data quality and generate insights into patient demographics, healthcare utilization, medical costs, insurance coverage, and procedures.

**Project Objectives**

- Establish relationships between database tables.
- Perform data quality checks and corrections.
- Engineer useful analytical features.
- Analyze patient demographics and healthcare utilization.
- Analyze healthcare costs and insurance coverage.
- Analyze medical procedures and readmission patterns.

| Name | Class | Score |
|-----|-------|-------|
| Seun | Data | 55 |
| David | Web | 88 |
| John | Digital | 90 |

| Table | Field | Description |
|---|---|---|
| encounters |  | Patient encounter data |
| encounters | Id | Primary Key. Unique Identifier of the encounter. |
| encounters | Start | The date and time (ISO 8601 UTC Date: `yyyy-MM-dd'T'HH:mm'Z'`) the encounter started. |
| encounters | Stop | The date and time (ISO 8601 UTC Date: `yyyy-MM-dd'T'HH:mm'Z'`) the encounter concluded. |
| encounters | Patient | Foreign key to the Patient. |
| encounters | Organization | Foreign key to the Organization. |
| encounters | Payer | Foreign key to the Payer. |
| encounters | EncounterClass | The class of the encounter, such as `ambulatory`, `emergency`, `inpatient`, `wellness`, or `urgentcare`. |
| encounters | Code | Encounter code from SNOMED-CT. |
| encounters | Description | Description of the type of encounter. |

``` SQL
--A. Creating relationhops between the tables
--1. Encounters and Tatients Tables -- Unique ID to the patients
	--Encounter table(PATIENT) -- Foreign key
	--Patients table(id) -- Primary Key

	--Adding primary key to ID column on Patient Table
Alter Table patients
Add constraint PK_id_patients
Primary key (id)

	--Adding Foreign key to PATIENT column on encounter Table
Alter table encounters
Add Constraint FK_Patient_encounters
Foreign key (Patient) References patients (id)
```

![](https://github.com/OluwaseunOkundalaye/Hospital-Analysis/blob/main/Data%20Modelling.png)

```
DAX Formula:
Price Per Sqm =
DIVIDE(
    [Transaction Price],
    [Property Size Sqm]
)
```

```Python
#Convert categorical columns
categorical_cols = ['contract_type', 'internet_service', 'payment_method']
for col in categorical_cols:
    df[col] = df[col].astype('category')
```

*PROBLEM STATEMENT*

This project focuses on predicting customer churn, specifically identifying whether a telecom customer is likely to leave the service or remain.

Data Source

This data was gotten from mavin analytics [website](https://github.com/OluwaseunOkundalaye/Hospital-Analysis)
