# India Crime Data: Relational Modeling, Analytics and Storage Design

DBMS course project (IIT Ropar, Group 1006) on a police and criminal case management database, built in MySQL using the India Crime Data dataset.

**Team:** Dhriti and Sonu (Group 1006)

## Overview

We designed a case-centered relational database for police FIRs, investigations, arrests and court tracking, and then analysed it with SQL. The project has three phases: conceptual modeling, MySQL implementation with analytical queries, and optimization (normalization, storage analysis and indexing).

## Dataset

- Source: [India Crime Data on Kaggle](https://www.kaggle.com/datasets/niranjankjdev/india-crime-data?select=ComplainantDetails.csv)
- Coverage: police FIRs, investigations, arrests and court records across **31 districts**, 2023 to 2026 (data up to 17 July 2026)
- Format: 11 relational CSV files (about 5.99 MB total)

| Table | Rows | Role | Key attributes |
| --- | --- | --- | --- |
| CaseMaster | 5,000 | Central crime/case record | CrimeNo, registration and incident dates, investigating officer, police station, court, GPS coordinates, BriefFacts |
| Accused | 12,392 | Accused persons linked to cases | AccusedMasterID, CaseMasterID, name, age, gender, PersonID |
| Victim | 5,000 | Victim of each case | VictimMasterID, CaseMasterID, name, age, gender |
| ComplainantDetails | 5,000 | Complainant of each case | ComplainantID, CaseMasterID, name, age, gender, religion, caste, occupation |
| ArrestSurrender | 9,372 | Arrest and surrender events | ArrestSurrenderID, CaseMasterID, type, date, investigating officer, court, accused |
| ChargesheetDetails | 2,475 | Chargesheet filed for a case | CSID, CaseMasterID, chargesheet date and type, police person |
| ActSectionAssociation | 5,000 | Links cases to acts and sections | (CaseMasterID, ActID), SectionID, ActOrderID, SectionOrderID |
| Employee | 500 | Police personnel | EmployeeID, designation, rank, KGID, unit, district |
| Unit | 250 | Police and administrative units | UnitID, UnitName, ParentUnit (command hierarchy), district, active status |
| Court | 80 | Court information | CourtID, CourtName, district, active status |
| District | 31 | District information | DistrictID, DistrictName, state, active status |

## Phase 1: Conceptual Design

- Chen ER diagram with **20 relationships** (19 binary and 1 unary: `Unit.ParentUnit` models the command hierarchy)
- Hub-and-spoke structure centered on `CaseMaster`
- One-to-one links from a case to its victim, complainant and chargesheet (a case has at most one chargesheet)
- One-to-many links: one case involves multiple accused persons and arrests
- Derived fields such as incident duration and employee age were left out to avoid redundancy
- Mapped the ER model to the relational schema

## Phase 2: MySQL Implementation and SQL Analytics

**Physical design (InnoDB)**
- 10 single-column primary keys and 1 composite primary key
- 20 foreign keys added with `ALTER TABLE` for referential integrity (default `RESTRICT` blocks deletes that would leave orphan records)
- Typed columns, for example `DECIMAL(9,6)` for GPS coordinates and `BIGINT` for FIR IDs

**15 analytical queries** using multi-table joins, `GROUP BY`/`HAVING`, date functions (`YEAR`, `MONTH`, `DATEDIFF`), `CASE`, derived tables, `NOT EXISTS` and `NULLIF`:

| Domain | Queries | What they answer |
| --- | --- | --- |
| Spatial load | Q1, Q2, Q5, Q15 | Cases by district and police station, places above average workload |
| Staff and courts | Q3, Q13, Q14 | Cases per investigating officer and per court, employees per unit |
| Pipeline speed | Q4, Q6, Q7, Q12 | Monthly registrations, chargesheet turnaround, slowest districts, chargesheet coverage |
| Accused and arrest gaps | Q8 to Q11 | Accused per case, age groups, district spread, cases with accused but no arrest record |

Example (Q11: cases with accused persons but no recorded arrest or surrender):

```sql
SELECT c.CaseMasterID, c.CrimeNo,
       COUNT(DISTINCT a.AccusedMasterID) AS NumberOfAccused
FROM CaseMaster c
JOIN Accused a ON c.CaseMasterID = a.CaseMasterID
WHERE NOT EXISTS (
    SELECT 1 FROM ArrestSurrender ar
    WHERE ar.CaseMasterID = c.CaseMasterID
)
GROUP BY c.CaseMasterID, c.CrimeNo
ORDER BY NumberOfAccused DESC;
```

**Key findings**
- 14 districts have more cases than the average district workload (Q5)
- Top police station: PS_Yamunanagar (Mysuru) with 35 cases (Q2); busiest court: District Sessions Court 1 (Belagavi) with 371 cases (Q13)
- Average time from FIR registration to chargesheet: **60.65 days** (Q6); slowest district: Hubballi at 63.47 days across 57 cases (Q7)
- Only **49.50%** of cases (2,475 of 5,000) have a chargesheet record (Q12)
- Registrations are steady across 2023 to 2025 (1,420 / 1,434 / 1,415); the 2026 count (731) is partial (Q4)
- **81.8%** of accused persons are aged 26 to 60 (Q9)

## Phase 3: Normalization, Storage and Indexing

**Functional dependencies and normalization**
- Identified candidate and primary keys and the main functional dependencies for all tables (for example, `CaseMasterID` determines the crime number, dates, officer, station, court, GPS and facts)
- `ActSectionAssociation` uses the composite key `(CaseMasterID, ActID)` for sections
- Checked 1NF, 2NF and 3NF: all 11 tables satisfy **3NF without decomposition**
- Anomaly analysis: new districts, courts and units can be inserted without cases; deleting cases keeps court metadata; court or unit edits happen in one place

**Storage analysis (16 KB blocks)**

| Metric | CaseMaster (5,000 rows) | Accused (12,392 rows) |
| --- | --- | --- |
| Assumed record size | 589 bytes | 266 bytes |
| Blocking factor / blocks | 27 records per block, 186 blocks | 61 records per block, 204 blocks |
| Theoretical size | 3.05 MB | 3.34 MB |
| Actual MySQL size (data + index) | 3.047 MB | 1.802 MB |

Accused is about 46% smaller in MySQL because `VARCHAR` columns store actual string bytes instead of worst-case padding.

**File organization trade-offs:** compared heap (fast inserts, full scans), sequential by date (good for range queries, costly mid-file inserts) and hash on `CaseMasterID` (fast exact lookups, no range support).

**Indexing:** proposed secondary B-tree indexes for the six core queries:

| Index | Supports |
| --- | --- |
| CaseMaster.PolicePersonID | Investigating officers handling 5 or more cases |
| CaseMaster.CrimeRegisteredDate | Monthly trends and date-range filters |
| ChargesheetDetails.CaseMasterID | Registration-to-chargesheet turnaround |
| Accused.CaseMasterID | Multi-accused cases and arrest checks |
| ArrestSurrender.CaseMasterID | Fast `NOT EXISTS` arrest verification |
| CaseMaster(PoliceStationID, CaseMasterID) | Covering index for station workload `GROUP BY` |

We also compared hash and B-tree access for exact lookups, date ranges and station-level filtering.

**Next step:** measure the effect of the proposed indexes with `EXPLAIN` and query timing.

## My contribution

I worked on **functional dependencies and normalization**:

- Identified functional dependencies and business rules for the tables
- Determined candidate keys and primary keys
- Checked each table for 1NF, 2NF and 3NF and analysed anomalies
- Assessed decompositions with lossless-join and dependency-preservation checks

## Repository contents

- `report/`: project report (PDF)
- `presentation/`: final presentation (PDF)
- `schema.sql` and `queries.sql`: to be added

## Tools

MySQL (InnoDB), MySQL Workbench, SQL
