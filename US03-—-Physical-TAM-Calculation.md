## 1. User Story
As a commercial analyst, I want to calculate the physical TAM for sensor installation, in order to estimate the maximum universe of monitorable points in Brazil.

---

## 2. Related Requirements
- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Functional Objective

Provide the calculation of the **physical TAM** based on the ANEEL analytical dataset already processed by the ETL pipeline, allowing the system to inform the **maximum number of technically monitorable points** for sensor installation, without considering commercial, financial or operational restrictions.

In the first version, the calculation will be implemented using the **electrical set (`conjunto elétrico`) as the base monitoring unit**, since it is the smallest stable analytical unit already available and consolidated in the current project dataset.

This functionality is part of the **commercial intelligence scope of Sprint 2**, representing one of the concrete metrics delivered to support Tecsys market decisions.

---

## 4. Consolidated Interpretation

The client defined that the physical TAM answers the question:

> “Where could the sensor fit?”

This means the indicator must represent the total technical installation universe, not the commercially viable or serviceable market.

For the first delivery, the project will adopt the **electrical set** as a **technical proxy for a monitorable point**. This decision was made to make the implementation feasible and consistent with the current available dataset, avoiding immediate dependency on more complex models based on segments, substations or feeders.

From an architectural perspective, the calculation will use only **public operational BDGD/ANEEL data stored in MongoDB**, with no dependency on sensitive data or interaction with the protected PostgreSQL layer.

---

## 5. First Version Scope

This version of the physical TAM includes:

- calculation based on **unique electrical sets**
- consolidation by **utility/distributor**
- display of the **overall total**
- display of a **summarized calculation memory**
- persistence of the aggregated result
- recalculation on demand and after data updates
- traceability by **import batch**
- display of the **last load date/time** and the **batch version identifier**, according to RNF05

This version does **not** include:

- economic TAM
- SAM
- criticality weighting
- deduction by operational feasibility
- multi-granular calculation by feeder, segment or substation
- operational filters using `ARE_LOC`
- filters by `network_type`

---

## 6. Business Rules

- TAM represents the **maximum possible technical universe**.
- The calculation must not consider:
  - sensor cost
  - commercial strategy
  - regulatory restrictions
  - market prioritization
  - sales feasibility
- The institutional unit **utility/distributor** must not be used as the counting unit for TAM.
- The base unit in the first version is the **electrical set**.
- Each electrical set must be counted **only once in the overall total**.
- An electrical set must be linked to a **valid utility/distributor** to compose utility-level aggregations.
- Duplicate records of the same electrical set must be ignored in the aggregated calculation.
- Records with missing complementary fields must not automatically invalidate the electrical set, as long as `id_conjunto_eletrico` is present and valid.
- The result by utility/distributor corresponds to the count of unique electrical sets associated with that utility/distributor.
- The overall total corresponds to the global count of unique electrical sets after deduplication.
- The TAM calculation must operate only on public BDGD/ANEEL data stored in MongoDB.
- Sensitive data stored in PostgreSQL does not participate in the calculation logic.
- The `ARE_LOC` field, preserved for future SAM usage, must not influence TAM in this version.
- The `network_type` field, derived during ETL, must not be used as a mandatory filter in this first TAM implementation.

---

## 7. Technical Definition of the Calculation

### 7.1 Calculation Unit
The calculation unit for the first version will be:

- `id_conjunto_eletrico`

### 7.2 Main Metric
The main metric will be:

- number of unique electrical sets

### 7.3 Main Formula
```text
TAM_FISICO_TOTAL = COUNT(DISTINCT id_conjunto_eletrico)
```

### 7.4 Formula by Utility/Distributor
```text
TAM_FISICO_POR_DISTRIBUIDORA =
COUNT(DISTINCT id_conjunto_eletrico)
GROUP BY distribuidora
```

### 7.5 Minimum Record Eligibility Condition
A record may compose the calculation when it has, at minimum:

- a valid and non-null `id_conjunto_eletrico`
- a valid `distribuidora` for utility-level aggregation

### 7.6 Deduplication Rules
If there are multiple rows for the same `id_conjunto_eletrico`, the system must consider only **one logical occurrence** in the final calculation.

Deduplication must occur before the final aggregation, using the minimum key:

```text
id_conjunto_eletrico
```

If the dataset contains multiple versions or batches, only the **active reference batch** must be considered for the calculation.

### 7.7 Traceability Rule
Each calculation must be associated with:

- `lote_referencia`
- `data_calculo`
- `regra_calculo_versao`

The same dataset and the same batch must always produce the same result.

---

## 8. Technical Assumptions for the Calculation

- The input dataset has already gone through ETL and standardization.
- The electrical set identifier has already been normalized.
- The calculation will be performed on the consolidated analytical dataset, not on raw ANEEL files.
- The reference batch must be explicit.
- The calculation must be reproducible: the same dataset and the same batch must generate the same result.
- The processing must be idempotent for the same data batch.
- The system architecture separates responsibilities between databases:
  - `PostgreSQL` for sensitive data
  - `MongoDB` for public BDGD/ANEEL data
- The physical TAM calculation must run only on MongoDB collections.
- The backend will be exposed via **FastAPI**, allowing consumption by the React frontend and automatic Swagger documentation.
- The ETL follows the `extract → transform → load` flow, with stage-level logs and batch version control.

---

## 9. Processing Logic

The calculation must follow the flow below:

1. Read the consolidated ANEEL analytical dataset in MongoDB.
2. Filter only the records from the active reference batch.
3. Select the minimum required fields:
   - `id_conjunto_eletrico`
   - `distribuidora`
   - `estado`
   - `ano`
   - `lote_importacao`
4. Remove records without `id_conjunto_eletrico`.
5. Deduplicate the records by `id_conjunto_eletrico`.
6. Calculate the overall total of unique electrical sets.
7. Calculate the aggregation by utility/distributor.
8. Persist the aggregated result in its own structure.
9. Return the data for API and dashboard consumption.
10. Register calculation metadata:
   - date/time
   - reference batch
   - applied filters
   - calculation rule version
11. Make available to the interface:
   - last load date/time
   - batch version identifier
   - summarized calculation memory

---

## 10. Data Source

The data comes from ANEEL and must be made available by the analytical layer after ETL.

### Storage Architecture
- **MongoDB**:
  - public BDGD/ANEEL data
  - dataset used for TAM calculation
- **PostgreSQL**:
  - user credentials
  - access profiles
  - sensitive data subject to LGPD
  - does not participate in TAM calculation

### Logical Sources Used
- analytical base of indicators by electrical set
- relationship base between electrical set and utility/distributor
- batch/import metadata
- `municipalities` / `CONJ` collection, when applicable as an analytical aggregation basis

### Minimum Expected Fields
- `id_conjunto_eletrico`
- `nome_conjunto_eletrico` or equivalent
- `distribuidora`
- `estado`
- `ano`
- `lote_importacao`
- `data_referencia`

### Note
The `network_type` and `ARE_LOC` fields, preserved during ETL, must remain available for future analytical evolution, but they are not part of the physical TAM logic in this first version.

---

## 11. Data Model

### 11.1 Input Analytical Base
Table or analytical collection used as the reference for the calculation.

#### Fields Used
- `id_conjunto_eletrico`
- `nome_conjunto_eletrico`
- `distribuidora`
- `estado`
- `ano`
- `lote_importacao`
- `data_referencia`
- `ativo_calculo` or equivalent active-batch indicator

### 11.2 Aggregated Output Structure
Table or collection used to persist the consolidated TAM result.

#### Suggested Structure: `indicadores_tam`
- `id`
- `data_calculo`
- `lote_referencia`
- `regra_calculo_versao`
- `filtros_aplicados`
- `total_tam_fisico`
- `total_por_distribuidora_json`
- `memoria_calculo`
- `status_calculo`

#### Suggested Complementary Normalized Structure: `indicadores_tam_distribuidora`
- `id`
- `tam_id`
- `distribuidora`
- `total_conjuntos`
- `data_calculo`

---

## 12. Persistence and Update Strategy

The TAM result must not be recalculated on every read request if there is already a valid result for the current batch.

### Recommended Strategy
- automatic recalculation after successful data load
- persistence of the aggregated result
- priority reading from the persisted aggregate
- manual recalculation on demand via administrative endpoint

### Advantages
- improved performance
- predictable results
- traceability
- lower processing cost in the read layer

### Relationship with RNF05
After a new data load, the system must:
- recalculate TAM when necessary
- update the displayed last load date/time
- update the displayed reference batch identifier

---

## 13. Endpoints

### 13.1 GET `/analytics/tam`
Returns the latest valid physical TAM calculation.

#### Expected Response
- overall total
- breakdown by utility/distributor
- calculation date
- reference batch
- calculation memory
- available or applied filters
- last load date/time

#### Example Response
```json
{
  "total_tam_fisico": 1523,
  "data_calculo": "2026-04-16T10:30:00Z",
  "data_ultima_carga": "2026-04-16T09:45:00Z",
  "lote_referencia": "aneel_2026_q1",
  "memoria_calculo": "TAM calculated based on the count of unique electrical sets in the ANEEL analytical dataset.",
  "por_distribuidora": [
    {
      "distribuidora": "Utility A",
      "total_conjuntos": 320
    },
    {
      "distribuidora": "Utility B",
      "total_conjuntos": 198
    }
  ]
}
```

### 13.2 POST `/analytics/tam/recalculate`
Executes the physical TAM recalculation for the current batch or for a given batch.

#### Optional Input
```json
{
  "lote_referencia": "aneel_2026_q1",
  "filtros": {
    "estado": "SP"
  }
}
```

#### Expected Output
- execution status
- calculation date/time
- used batch
- recalculated total
- aggregation summary

---

## 14. API Technical Requirements

- The read endpoint must preferably respond from the persisted aggregated structure.
- The recalculation endpoint must be restricted to administrative or internal context.
- The calculation must be deterministic for the same batch.
- Recalculation must not generate duplicated valid aggregates for the same batch and the same rule.
- The system must record technical execution logs.
- The system must allow basic auditing of the batch used.
- The endpoint must return a clear error when no processed base is available.
- The API must be implemented in **FastAPI**.
- The route must be automatically documented in the backend Swagger/OpenAPI.
- The calculation must operate on data loaded in MongoDB, without dependency on the PostgreSQL layer.

### Expected Errors
- `404` when no calculation is available
- `409` when recalculation is in progress
- `422` when the informed batch is invalid
- `500` in case of processing failure

---

## 15. Presentation Structure

In the first version, the physical TAM indicator will be presented as a **card on the main platform dashboard**, and not as a dedicated screen.

### 15.1 Planned Components
- main card with total physical TAM
- tooltip or help text with summarized calculation memory
- update date indicator
- reference batch indicator
- future possibility of utility/distributor detail view

### 15.2 Expected Behavior
- the card must display the overall physical TAM total
- the card must display the calculation date or reference batch
- when interacting with the card, the user may in the future access a detailed view if such functionality is implemented
- while no dedicated screen exists, the visualization must remain summarized on the dashboard

### 15.3 Planned Evolution
In future versions, the indicator may evolve into a dedicated analytical screen with:
- detail by utility/distributor
- filters
- expanded calculation memory
- export

---

## 16. Calculation Memory

The system must explicitly display:

- indicator definition
- formula used
- execution date
- used batch
- applied business rule

### Example Text
> Physical TAM calculated as the number of unique electrical sets in the ANEEL analytical dataset, considering the processed reference batch and without applying commercial or financial filters.

### Note
The system will not display the financial value of TAM in this version, since the client did not provide the sensor unit cost.

---

## 17. Acceptance Criteria

- The system must calculate TAM as the count of unique electrical sets.
- The system must ensure that each electrical set is counted only once in the overall total.
- The calculation must use `id_conjunto_eletrico` as the deduplication key.
- The system must consolidate the result by utility/distributor.
- The system must display the overall physical TAM total.
- The system must persist the result in an aggregated structure.
- The calculation must run after dataset updates or on demand.
- The system must register the batch and calculation date.
- The system must display the last load date/time and the batch identifier.
- The read endpoint must return the calculation memory.
- The recalculation endpoint must allow controlled reprocessing.
- Filters must correctly affect the displayed results.
- The system must not consider sensor cost in the calculation.
- The system must not use utility/distributor as the TAM counting unit.
- Duplicate records must not inflate the indicator.
- Records with missing complementary fields may still be considered as long as they contain a valid `id_conjunto_eletrico`.
- The calculation must use only public operational data stored in MongoDB.
- The API must be available through FastAPI with automatic documentation.

---

## 18. Consolidated Client Decisions

- TAM answers the question: “Where could the sensor fit?”
- The calculation must not use utilities/distributors as the measurement unit.
- The project may use the electrical set as the initial proxy for a monitorable point.
- The financial value will not be calculated in this version.

---

## 19. Known Technical Risks

- the electrical set is an analytical proxy, not the final ideal physical installation unit
- future changes in granularity may require revision of the formula
- registration inconsistencies across batches may affect deduplication
- incomplete datasets may reduce indicator coverage without invalidating the calculation

---

## 20. Future Evolution

Planned future evolutions:

- calculation by feeder
- calculation by substation
- calculation by network segment
- hybrid multi-granular composition
- economic TAM
- TAM versus SAM comparison
- more refined eligibility rules by sensor technology
- future use of `ARE_LOC` as an operational filter in SAM
- future use of `network_type` for analytical segmentation

---

## 21. Final Technical Notes

The choice of `electrical set` in this version was adopted for three main reasons:

- reducing implementation complexity
- ensuring delivery within the sprint
- maintaining adherence to the analytical dataset already available in the project

This approach enables a technically consistent first delivery, with traceability, persistence and future evolution capability toward physical units closer to the real installation points of the sensors.

The architectural separation between **MongoDB** for public operational data and **PostgreSQL** for sensitive data reduces improper coupling, simplifies LGPD compliance and makes it explicit that TAM calculation belongs exclusively to the public analytical layer.

---

## 22. Artifact References

| Artifact | Description | Link | Status |
|---|---|---|---|
| Main Dashboard | Context where the physical TAM card will be displayed | _insert artifact link when available_ | In definition |
| TAM Card on Dashboard | Summarized display of the physical TAM indicator | N/A | Not yet designed |
| Detailed TAM Screen | Future analytical view of the indicator | N/A | Not defined |