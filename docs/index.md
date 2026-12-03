# NUH EPR Research Metadata

This site is the **data dictionary and metadata reference** for the Electronic Patient Record (EPR) research dataset from **Nottingham University Hospitals NHS Trust (NUH)**, one of the largest acute NHS trusts in England, serving a population of approximately 2.5 million across Nottinghamshire and surrounding counties.

The pages here describe the dataset's structure: its tables, fields, data types, permitted values, and coding standards. The dataset is a pseudonymised research view; access to the data requires a formal data access request.

---

## Dataset

### [Electronic Patient Record (EPR)](schema/index.md)

The core patient-level data from the hospital's electronic patient record. The dataset is made of several tables. Each table links to the others, and to the disease-specific datasets ([SACT](https://health-informatics-uon.github.io/nuh-data-sact/) and [COSD](https://health-informatics-uon.github.io/nuh-data-cosd/)), through the pseudonymised NHS number.

**Tables:**

| Table | Detail |
|---|---|
| [Core demographics](schema/CoreDemographics.md) | Pseudonymised NHS number, first-of-month date of birth, deceased flag and date of death, sex, gender identity, administrative gender, ethnicity, marital status, religion, nationality, Lower Layer Super Output Area (LLSOA) |

More tables, for example visits, ward stays and follow-up status, will be added over time.

**Coding standards:** NHS Data Dictionary national codes

---

## Geographic and Temporal Coverage

| Dataset | Geography | Start | End | Frequency |
|---|---|---|---|---|
| EPR | Nottinghamshire, England | 2020-01-01 | Ongoing | Continuous |
