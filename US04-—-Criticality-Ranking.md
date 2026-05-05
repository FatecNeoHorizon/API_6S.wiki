## 1. User Story

As a data analyst, I want to visualize and rank utilities based on DEC and FEC continuity indicators, so that I can identify which utilities present worse continuity performance and support technical analysis.

---

## 2. Related Requirements

- RF06 — Analytical Ranking and Sorting
- RF03 — Continuity Indicators Dashboard
- RF01 — ETL Pipeline and Data Availability

---

## 3. Functional Objective

Provide an analytical view for comparing utilities based on observed continuity indicators, mainly DEC and FEC.

The objective of this functionality is to allow the user to:

- view DEC and FEC indicators
- compare utilities
- identify utilities with worse continuity performance
- visualize the data in ranked order
- support technical decision-making based on observed values

In this version, the ranking is analytical and based on observed DEC/FEC values. It does not include formal criticality classification, regulatory target comparison, Machine Learning, forecasting, or predictive models.

---

## 4. Consolidated Interpretation

Although the broader requirement may mention criticality and losses, the implemented sprint scope focuses on an analytical DEC/FEC ranking.

The delivered version should therefore be interpreted as:

- DEC and FEC as the main indicators
- ranking by observed indicator values
- frontend-based visualization and sorting
- support for analytical comparison between utilities

Formal criticality classification, target comparison, loss-based prioritization, and traceability structures are considered future evolutions.

---

## 5. First Version Scope

This version includes:

- visualization of DEC indicators
- visualization of FEC indicators
- ranking of utilities based on DEC and FEC
- analytical table with utility, DEC and FEC values
- ordering by worse observed indicators
- frontend presentation of the ranking
- support for identifying utilities with worse continuity performance

This version does not include:

- formal criticality levels such as high, medium or low
- DEC/FEC status based on regulatory targets
- comparison against DEC/FEC targets
- losses as a criticality criterion
- dedicated `/analytics/criticality-ranking` endpoint
- persisted criticality ranking structure
- Machine Learning
- regression
- forecasting
- heatmap
- ranking by individual network assets

---

## 6. Business Rules

### 6.1 Main Indicators

The primary analysis uses:

- DEC
- FEC

### 6.2 Ranking Logic

The ranking must prioritize utilities with worse continuity indicators.

The default ranking is based on:

```text
DEC descending
FEC descending
```

This means utilities with higher DEC and FEC values are considered more relevant for analysis.

### 6.3 General Rules

- each utility must be displayed with its DEC and FEC values
- ranking is based only on observed values available in the dataset
- no forecasting or statistical inference is applied
- no formal criticality class is calculated in this version
- losses are not used as a ranking criterion in this version

---

## 7. Technical Definition of the Calculation

### 7.1 Analysis Unit

The main analysis unit is:

- `distribuidora`

### 7.2 Main Metrics

- `DEC`
- `FEC`

### 7.3 Ranking Calculation

The frontend receives the DEC/FEC data and sorts the result analytically.

Example rule:

```text
ORDER BY DEC DESC, FEC DESC
```

The highest values appear first, allowing the user to identify utilities with worse continuity performance.

---

## 8. Technical Assumptions

- the ANEEL dataset must already be processed through the ETL pipeline
- DEC and FEC indicators must be available by utility
- the backend provides the required DEC/FEC data
- the frontend is responsible for presenting and ordering the ranking
- the calculation is deterministic for the same input data
- this version does not persist a separate ranking result

---

## 9. Processing Logic

1. Read the available DEC/FEC analytical data.
2. Return the indicators through the existing backend endpoint.
3. Load the data in the frontend.
4. Display the utilities in a table.
5. Sort the table by DEC and FEC values.
6. Present the utilities with worse indicators at the top.

---

## 10. Data Source

The data comes from ANEEL and is made available after ETL.

### Logical Source

- DEC/FEC continuity indicators dataset

### Minimum Expected Fields

- `distribuidora`
- `DEC`
- `FEC`

---

## 11. Endpoint

### Existing Endpoint

The current implementation uses:

```text
GET /get-dec-fec
```

This endpoint returns the DEC/FEC data used by the frontend to build the analytical ranking.

A dedicated endpoint for criticality ranking may be created in a future version.

---

## 12. Screen Structure

### 12.1 Components

- DEC/FEC indicators view
- analytical ranking table

### 12.2 Main Table

Columns:

- Distribuidora
- DEC
- FEC

### 12.3 Expected Behavior

- the table displays utilities and their DEC/FEC indicators
- the table is ordered by worse observed continuity indicators
- higher DEC/FEC values appear with greater analytical priority
- the screen supports visual comparison between utilities

---

## 13. Acceptance Criteria

- The system must display DEC and FEC indicators by utility.
- The system must rank utilities based on observed DEC/FEC values.
- Utilities with worse DEC/FEC indicators must appear with higher priority.
- The frontend must present the ranking in a clear analytical table.
- The system must use available ETL data.
- The system must not use Machine Learning or forecasting in this version.
- The system must not require formal criticality classification in this version.
- The system must not require target comparison in this version.
- The system must not require losses as a ranking criterion in this version.

---

## 14. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- formal criticality classification: high, medium, low
- `status_dec` and `status_fec`
- comparison with `meta_dec` and `meta_fec`
- use of losses as tie-breaker or reinforcement factor
- dedicated endpoint `/analytics/criticality-ranking`
- columns for DEC Target, FEC Target, Losses and Criticality
- manual sorting by criticality, DEC, FEC or losses
- filter by criticality
- ranking traceability by batch and load date
- persistence in `ranking_criticidade`
- recalculation endpoint

---

## 15. Future Evolution

In future versions, this story may evolve to include:

- formal criticality score
- classification as high, medium and low
- comparison against regulatory targets
- DEC/FEC compliance status
- losses as complementary prioritization criterion
- dedicated backend endpoint for criticality ranking
- persistence of calculated ranking
- traceability by batch and load date
- advanced filters
- export respecting filters and sorting
- heatmap integration
- predictive models

---

## 16. Final Technical Notes

This version delivers an analytical DEC/FEC ranking focused on observed continuity indicators.
The implementation supports the identification of utilities with worse continuity performance, while keeping criticality classification, target comparison, losses-based prioritization and ranking persistence as planned future improvements.

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| DEC/FEC Indicators Screen | UI | Visual reference for the DEC/FEC indicators screen with ranking and complementary losses | [UI-DESIGN.md#5-decfec-indicators](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#5-decfec-indicators) | Validated reference |
| Criticality Ranking Table | Functionality | Analytical sorting by criticality based on DEC/FEC and losses | N/A | In definition |
