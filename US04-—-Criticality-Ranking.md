## 1. User Story
As a data analyst, I want to rank regions based on continuity and loss indicators, so that I can identify the most critical areas and support technical and commercial decisions.

---

## 2. Related Requirements
- RF06 — Analytical Criticality Ranking and Sorting
- RF03 — Continuity and Loss Indicators Dashboard
- RF01 — ETL Pipeline and Data Versioning
- RNF05 — Post-Load Consistency and Traceability

---

## 3. Functional Objective

Provide an analytical feature for **classifying and sorting utilities/regions by criticality**, using **DEC** and **FEC** continuity indicators as the primary basis and **loss indicators** as complementary support.

The objective of this functionality is to allow the user to:

- view network continuity indicators
- compare utilities or regions
- automatically classify records by criticality level
- sort the table according to this criticality
- support technical and commercial decisions on where to act first

In the first version, criticality will be calculated through analytical rules and sorting over observed values, **without the use of Machine Learning or predictive models**.

---

## 4. Consolidated Interpretation

Although the original wording of the story mentions “ranking of regions by energy losses,” the actual sprint functionality is centered on an **analytical DEC/FEC view**, with losses as a complementary indicator, adding a **criticality** layer to improve prioritization.

The functional logic therefore becomes:

- **DEC and FEC** as primary indicators
- **losses** as a complementary dimension
- **criticality** as the classification rule
- **ranking/sorting** as the ordering mechanism from most critical to least critical

Therefore, this story should not be treated as a pure loss ranking, nor merely as a continuity dashboard.  
It represents an **analytical prioritization by criticality**, based on continuity and reinforced by losses.

---

## 5. First Version Scope

This version includes:

- visualization of `DEC` and `FEC` indicators
- display of losses as complementary information
- classification of each utility/region by criticality
- sorting by criticality
- alternative sorting by DEC, FEC or losses
- period-based filters
- analytical table with status/criticality
- time series of the main indicators
- traceability by batch and load date

This version does **not** include:

- Machine Learning
- regression
- future forecasting
- trained statistical scoring
- heatmap within this same story
- ranking by individual network assets

---

## 6. Business Rules

### 6.1 Main Indicators
The primary analysis must use:

- `DEC`
- `FEC`

### 6.2 Complementary Indicator
The feature must also display:

- technical losses and/or total losses, depending on dataset availability

### 6.3 Criticality
Criticality must be used as the analytical prioritization rule.

It must reflect:

- worse performance in `DEC`
- worse performance in `FEC`
- high losses as a complementary tie-breaker or reinforcement factor

### 6.4 Sorting
The table must allow:

- default sorting by criticality
- alternative sorting by:
  - DEC
  - FEC
  - losses

### 6.5 General Rules
- all data must respect the selected period
- each utility/region must appear only once in the final table
- criticality must be derived from observed values in the selected period
- the feature must not use forecasting or statistical inference in this version

---

## 7. Technical Definition of the Calculation

### 7.1 Analysis Unit
The main table unit will be:

- `distribuidora`

or, when applicable in the consolidated dataset:

- `regiao`

### 7.2 Main Metrics
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`

### 7.3 Complementary Metrics
- `perdas_tecnicas`
- `perdas_nao_tecnicas`
- `perdas_totais`

### 7.4 Main Indicator Calculations

#### Average DEC for the period
```text
DEC_PERIODO = AVG(dec_apurado)
```

#### Average FEC for the period
```text
FEC_PERIODO = AVG(fec_apurado)
```

#### Average losses for the period
```text
PERDAS_PERIODO = AVG(perdas_totais)
```

### 7.5 Percentage Against Target
```text
PERCENTUAL_DEC = dec_apurado / meta_dec
PERCENTUAL_FEC = fec_apurado / meta_fec
```

### 7.6 Base Classification by Indicator
```text
IF percentual <= 0.50 → Compliant
IF percentual > 0.50 AND percentual <= 1.00 → Warning
IF percentual > 1.00 → Critical
```

### 7.7 Final Criticality Rule
The final criticality must follow the worst condition among the primary indicators, using losses as a complementary factor.

Example of initial rule:

```text
IF status_dec = "critical" OR status_fec = "critical" → criticality = "high"
IF status_dec = "warning" OR status_fec = "warning" → criticality = "medium"
IF status_dec = "compliant" AND status_fec = "compliant" → criticality = "low"
```

Refinement with losses:
```text
IF criticality = "medium" AND perdas_totais above the period average → increase sorting priority
```

### 7.8 Default Sorting
```text
ORDER BY criticality DESC, dec_apurado DESC, fec_apurado DESC
```

Or, in a version with an auxiliary score:
```text
criticality_score = peso_dec + peso_fec + peso_perdas
ORDER BY criticality_score DESC
```

### 7.9 MVP Recommendation
For the MVP, the simplest and most stable implementation is:

1. calculate DEC status
2. calculate FEC status
3. define final criticality by the worst condition
4. use losses as a secondary tie-breaker
5. sort from most critical to least critical

---

## 8. Technical Assumptions

- the ANEEL dataset must already be processed through ETL
- `DEC` and `FEC` indicators must be available by utility/region and period
- losses must be available as complementary data
- regulatory targets must be available or associable
- the system must use only the active analytical batch
- the calculation must be deterministic for the same period and batch
- the backend will be implemented in FastAPI
- public operational data must be stored in MongoDB

---

## 9. Processing Logic

1. Read the consolidated analytical dataset.
2. Filter the active reference batch.
3. Apply the selected period.
4. Select the required fields:
   - utility/region
   - DEC
   - FEC
   - DEC target
   - FEC target
   - losses
   - batch
5. Consolidate the values by analytical unit.
6. Calculate DEC and FEC for the period.
7. Calculate the regulatory status of DEC and FEC.
8. Calculate the final criticality.
9. Apply losses as a complementary prioritization criterion.
10. Sort the results.
11. Return the structured data.
12. Record:
   - period
   - batch
   - date/time
   - applied criticality rule

---

## 10. Data Source

The data comes from ANEEL and must be made available after ETL.

### Logical Sources
- `distribution_indices`
- `energy_losses_tariff`
- batch/import metadata

### Minimum Expected Fields
- `distribuidora`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`
- `lote_importacao`
- `data_referencia`

---

## 11. Data Model

### 11.1 Input Analytical Base
Fields used:
- `distribuidora`
- `ano`
- `mes`
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`
- `lote_importacao`
- `data_referencia`

### 11.2 Suggested Aggregated Structure
#### `ranking_criticidade`
- `id`
- `data_calculo`
- `lote_referencia`
- `periodo_inicio`
- `periodo_fim`
- `regra_calculo_versao`
- `resultado_json`
- `status_calculo`

#### `ranking_criticidade_item`
- `id`
- `ranking_id`
- `distribuidora`
- `dec_apurado`
- `fec_apurado`
- `perdas_totais`
- `status_dec`
- `status_fec`
- `criticidade`
- `ordem`

---

## 12. Endpoints

### 12.1 GET `/analytics/criticality-ranking`
Returns the ranking by criticality.

#### Expected Response
- utility/region
- DEC
- DEC target
- FEC
- FEC target
- losses
- criticality
- applied period
- reference batch

### 12.2 GET `/analytics/criticality-dashboard`
Returns aggregated data for analytical visualization.

#### Expected Response
- cards
- time series
- criticality distribution
- main ranking

### 12.3 POST `/analytics/criticality-ranking/recalculate`
Recalculates the ranking for the informed batch and period.

---

## 13. Screen Structure

### 13.1 Components
- summary cards
- DEC/FEC time series chart
- criticality distribution chart
- criticality-ranked table

### 13.2 Main Table
Columns:
- Utility
- DEC
- DEC Target
- FEC
- FEC Target
- Losses
- Criticality

### 13.3 Expected Behavior
- the table must be initially sorted by criticality
- the user must be able to sort by DEC, FEC and losses
- the selected period must affect all components
- filtering must refine the displayed data
- export must respect active filters and sorting

---

## 14. Filters

The system must allow:

- `7 days`
- `30 days`
- `90 days`
- `1 year`
- `custom`

Additional filters:
- utility
- criticality
- sorting criterion

---

## 15. Search Field

The system must allow search by:

- utility name

The search must:
- be dynamic
- filter the table results

---

## 16. Presentation Format

- cards with summarized indicators
- line charts for time evolution
- criticality distribution chart
- analytical table with criticality badge
- losses displayed as a complementary column to support prioritization

---

## 17. Acceptance Criteria

- The system must calculate criticality based on DEC and FEC.
- The system must consider losses as a complementary support factor.
- The system must sort the table from most critical to least critical.
- The user must be able to sort by DEC, FEC and losses.
- The system must respect the selected period.
- The system must display all expected columns.
- The system must allow search and filtering.
- The system must record the batch and load date.
- The system must not use Machine Learning or forecasting in this version.
- The endpoint must return a consistent structure for the frontend.

---

## 18. Consolidated Client Decisions

- the main analysis must focus on network continuity through DEC/FEC
- losses must exist as a complementary view
- the feature must support technical and commercial prioritization
- there must be no forecasting or ML-based criticality in this first version

---

## 19. Future Evolution

- formal composite criticality score
- integrated heatmap
- ranking by electrical set
- more advanced geographic filters
- predictive models
- commercial prioritization with TAM/SAM

---

## 20. Final Technical Notes

This story represents a **criticality ranking feature**, primarily based on `DEC` and `FEC`, using losses as a complementary variable for sorting and analytical support.

This keeps it aligned with the Sprint 2 need to prioritize regions without reducing the feature to a pure loss ranking and without confusing it with a simple indicator screen.

---

## 21. Known Technical Risks

- the absence of a single final criticality formula may generate interpretation differences
- inadequate temporal aggregation may distort DEC and FEC
- missing or inconsistent targets may impact classification
- the use of losses as a complementary criterion must remain simple in the MVP

---

## 22. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| DEC/FEC Indicators Screen | UI | Visual reference for the DEC/FEC indicators screen with ranking and complementary losses | [UI-DESIGN.md#5-decfec-indicators](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#5-decfec-indicators) | Validated reference |
| Criticality Ranking Table | Functionality | Analytical sorting by criticality based on DEC/FEC and losses | N/A | In definition |
