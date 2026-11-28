# Police Case Management Database

DBMS course project (IIT Ropar, Group 1006) on a police and criminal case management database built in MySQL using India crime dataset.

## Overview

The database stores information about criminal cases, complainants, victims, accused persons, arrests, charge sheets, courts and police units. The project covers schema design, normalization, and database analysis across multiple phases.

## Database

Database name: `India Crime Dataset`

The schema has 11 tables:

| Table | Purpose |
| --- | --- |
| CaseMaster | [one-line description] |
| ComplainantDetails | [one-line description] |
| Victim | [one-line description] |
| Accused | [one-line description] |
| ArrestSurrender | [one-line description] |
| ChargesheetDetails | [one-line description] |
| ActSectionAssociation | [one-line description] |
| Court | [one-line description] |
| District | [one-line description] |
| Unit | [one-line description] |
| Employee | [one-line description] |

## My contribution

I worked on **Phase 2, Task 1: Functional Dependencies and Normalization**:

- Identified functional dependencies and business rules for [number] tables
- Determined candidate keys and primary keys
- Checked each table for 1NF, 2NF and 3NF
- Identified redundancy and update, insert and delete anomalies
- Decomposed relations where needed, with lossless-join and dependency-preservation checks

## Project phases

1. **Phase 1:** ER model and schema
2. **Phase 2:** Functional dependencies, normalization and SQL analysis
3. **Phase 3:** Storage and indexing analysis (B-tree indexes)

## Repository contents

- `report/`: project report (PDF)
- `schema.sql`: table definitions *(to be added)*
- `queries.sql`: sample analytical queries *(to be added)*

## Tech

MySQL Work Bench, SQL

## Dataset

India Crime Data: [https://www.kaggle.com/datasets/niranjankjdev/india-crime-data?select=ComplainantDetails.csv]
