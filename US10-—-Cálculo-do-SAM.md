## 1. User Story
As a commercial analyst, I want a SAM indicator, in order to identify the accessible market for the product by region based on technical and regulatory criteria.

---

## 2. Related Requirements
- RF08 — SAM Calculation
- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline and Data Versioning
- RNF05 — Post-Load Consistency and Traceability

---

## 3. Functional Objective

Provide the calculation of the **physical SAM** based on the physical TAM already generated from the ANEEL analytical dataset processed by the ETL pipeline, allowing the system to inform the **accessible subset of technically monitorable points** where the Tecsys solution is considered viable according to technical, regulatory and operational criteria.

In the first version, the calculation will use the **same analytical unit as TAM**, that is, the **electrical set (`conjunto elétrico`)**, so that SAM can be represented as a filtered subset of the TAM universe.

This functionality is part of the **commercial intelligence scope of Sprint 3**, complementing TAM by indicating not only where the sensor could fit, but where it **makes sense and is viable to sell**.

---

## 4. Consolidated Interpretation

The client defined that the physical SAM answers the question:

> “Where does it make sense and is it viable to sell?”

This means the indicator must represent the subset of the physical TAM where the product is considered realistically applicable according to technical, regulatory and operational rules.

For the first delivery, the project will adopt the **electrical set** as the analytical proxy for accessibility, maintaining consistency with the physical TAM already defined in Sprint 2.

From an architectural perspective, the calculation will use only **public operational BDGD/ANEEL data stored in MongoDB**, with no dependency on sensitive data or interaction with the protected PostgreSQL layer.

In this version, the SAM will be implemented as a **count-based filtered indicator**, without economic conversion and without weighted scoring.

---

## 5. First Version Scope

This version of the physical SAM includes:

- calculation based on the **same electrical set universe used by TAM**
- application of **boolean/exclusion filters** over the TAM base
- consolidation by **utility/distributor**
- display of the **overall total**
- optional comparison between TAM and SAM totals
- display of a **summarized calculation memory**
- persistence of the aggregated result
- recalculation on demand and after data updates
- traceability by **import batch**
- display of the **last load date/time** and the **batch version identifier**, according to RNF05

This version does **not** include:

- economic SAM
- weighted scoring model
- probabilistic or statistical filtering
- commercial pricing logic
- multi-granular calculation by feeder, segment or substation
- advanced commercial prioritization score

---

## 6. Business Rules

- SAM represents the **accessible and viable subset of TAM**.
- The SAM calculation must start from the **already valid TAM universe**.
- The calculation must apply **boolean/exclusion filters**, not weighted scoring, in the first version.
- The institutional unit **utility/distributor** must not be used as the counting unit for SAM.
- The base unit in the first version is the **electrical set**.
- Each electrical set must be counted **only once in the overall total**.
- An electrical set must be linked to a **valid utility/distributor** to compose utility-level aggregations.
- Duplicate records of the same electrical set must be ignored in the aggregated calculation.
- Records with missing complementary fields may be excluded if they prevent viability evaluation.
- The result by utility/distributor corresponds to the count of unique electrical sets that passed all SAM filters.
- The overall total corresponds to the global count of unique electrical sets after filtering and deduplication.
- The SAM calculation must operate only on public BDGD/ANEEL data stored in MongoDB.
- Sensitive data stored in PostgreSQL does not participate in the calculation logic.
- The SAM must not be converted into financial value in this version.

### 6.1 Mandatory First-Version Filters
The first version should apply, at minimum, the following filters when data is available and validated:

- **technical filter**:
  - compatible voltage range
  - compatible infrastructure/application context
- **regulatory filter**:
  - electrical sets with relevant DEC/FEC condition
- **operational filter**:
  - `ARE_LOC != dense urban`
- **analytical support filter**:
  - elevated losses, when relevant to the use case

### 6.2 Filter Logic
The recommended first-version logic is:

- an electrical set is included in SAM only if it passes all mandatory filters
- optional filters may refine the result further
- no weighting or ranking score is required in the MVP

---

## 7. Technical Definition of the Calculation

### 7.1 Calculation Unit
The calculation unit for the first version will be:

- `id_conjunto_eletrico`

### 7.2 Main Metric
The main metric will be:

- number of unique electrical sets that satisfy SAM viability criteria

### 7.3 Main Formula
```text
SAM_FISICO_TOTAL =
COUNT(DISTINCT id_conjunto_eletrico WHERE criterios_sam = true)
```

### 7.4 Formula by Utility/Distributor
```text
SAM_FISICO_POR_DISTRIBUIDORA =
COUNT(DISTINCT id_conjunto_eletrico)
GROUP BY distribuidora
WHERE criterios_sam = true
```

### 7.5 Minimum Record Eligibility Condition
A record may compose the calculation when it has, at minimum:

- a valid and non-null `id_conjunto_eletrico`
- a valid `distribuidora`
- sufficient attributes to evaluate the SAM filters

### 7.6 Mandatory Filter Evaluation
The first version should evaluate filters such as:

```text
FILTRO_TENSAO = faixa_tensao_compativel = true
FILTRO_CRITICIDADE = dec_fec_relevante = true
FILTRO_OPERACIONAL = ARE_LOC != "dense urban"
FILTRO_PERDAS = perdas_elevadas = true (when applicable)
```

### 7.7 Final Inclusion Rule
```text
CRITERIOS_SAM = FILTRO_TENSAO
            AND FILTRO_CRITICIDADE
            AND FILTRO_OPERACIONAL
            AND FILTRO_PERDAS (if required in the chosen rule set)
```

### 7.8 Deduplication Rules
If there are multiple rows for the same `id_conjunto_eletrico`, the system must consider only **one logical occurrence** in the final calculation.

Deduplication must occur before the final aggregation, using the minimum key:

```text
id_conjunto_eletrico
```

If the dataset contains multiple versions or batches, only the **active reference batch** must be considered for the calculation.

### 7.9 Traceability Rule
Each calculation must be associated with:

- `lote_referencia`
- `data_calculo`
- `regra_calculo_versao`

The same dataset, the same batch and the same SAM rule version must always produce the same result.

---

## 8. Technical Assumptions for the Calculation

- The physical TAM base has already been calculated and is available.
- The input dataset has already gone through ETL and standardization.
- The electrical set identifier has already been normalized.
- The calculation will be performed on the consolidated analytical dataset, not on raw ANEEL files.
- The reference batch must be explicit.
- The calculation must be reproducible: the same dataset and the same batch must generate the same result.
- The processing must be idempotent for the same data batch.
- The system architecture separates responsibilities between databases:
  - `PostgreSQL` for sensitive data
  - `MongoDB` for public BDGD/ANEEL data
- The physical SAM calculation must run only on MongoDB collections.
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
   - `ARE_LOC`
   - `network_type`
   - viability-related indicator fields
4. Remove records without `id_conjunto_eletrico`.
5. Deduplicate the records by `id_conjunto_eletrico`.
6. Evaluate the mandatory SAM filters.
7. Select only the electrical sets that satisfy the viability rule.
8. Calculate the overall total of unique electrical sets included in SAM.
9. Calculate the aggregation by utility/distributor.
10. Persist the aggregated result in its own structure.
11. Return the data for API and dashboard consumption.
12. Register calculation metadata:
   - date/time
   - reference batch
   - applied filters
   - calculation rule version
13. Make available to the interface:
   - last load date/time
   - batch version identifier
   - summarized calculation memory

---

## 10. Data Source

The data comes from ANEEL and must be made available by the analytical layer after ETL.

### Storage Architecture
- **MongoDB**:
  - public BDGD/ANEEL data
  - dataset used for SAM calculation
- **PostgreSQL**:
  - user credentials
  - access profiles
  - sensitive data subject to LGPD
  - does not participate in SAM calculation

### Logical Sources Used
- physical TAM base
- analytical base of indicators by electrical set
- relationship base between electrical set and utility/distributor
- batch/import metadata
- `municipalities` / `CONJ` collection, when applicable as an analytical aggregation basis
- preserved ETL fields such as:
  - `ARE_LOC`
  - `network_type`

### Minimum Expected Fields
- `id_conjunto_eletrico`
- `nome_conjunto_eletrico` or equivalent
- `distribuidora`
- `estado`
- `ano`
- `lote_importacao`
- `data_referencia`
- `ARE_LOC`
- `network_type`
- viability-related fields for DEC/FEC and losses

### Note
The first version uses the same analytical level as TAM and applies viability filters over it. No financial conversion will be performed in this stage.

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
- `ARE_LOC`
- `network_type`
- `ativo_calculo` or equivalent active-batch indicator

### 11.2 Aggregated Output Structure
Table or collection used to persist the consolidated SAM result.

#### Suggested Structure: `indicadores_sam`
- `id`
- `data_calculo`
- `lote_referencia`
- `regra_calculo_versao`
- `filtros_aplicados`
- `total_sam_fisico`
- `total_por_distribuidora_json`
- `memoria_calculo`
- `status_calculo`

#### Suggested Complementary Normalized Structure: `indicadores_sam_distribuidora`
- `id`
- `sam_id`
- `distribuidora`
- `total_conjuntos`
- `data_calculo`

---

## 12. Persistence and Update Strategy

The SAM result must not be recalculated on every read request if there is already a valid result for the current batch and rule version.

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

- recalculate SAM when necessary
- update the displayed last load date/time
- update the displayed reference batch identifier

---

## 13. Endpoints

### 13.1 GET `/analytics/sam`
Returns the latest valid physical SAM calculation.

#### Expected Response
- overall total
- breakdown by utility/distributor
- calculation date
- reference batch
- calculation memory
- available or applied filters
- last load date/time
- optional comparative value with TAM

#### Example Response
```json
{
  "total_sam_fisico": 842,
  "total_tam_fisico": 1523,
  "data_calculo": "2026-05-15T10:30:00Z",
  "data_ultima_carga": "2026-05-15T09:45:00Z",
  "lote_referencia": "aneel_2026_q2",
  "memoria_calculo": "SAM calculated as the subset of unique electrical sets that satisfy technical, regulatory and operational viability criteria.",
  "por_distribuidora": [
    {
      "distribuidora": "Utility A",
      "total_conjuntos": 180
    },
    {
      "distribuidora": "Utility B",
      "total_conjuntos": 132
    }
  ]
}
```

### 13.2 POST `/analytics/sam/recalculate`
Executes the physical SAM recalculation for the current batch or for a given batch.

#### Optional Input
```json
{
  "lote_referencia": "aneel_2026_q2",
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
- The calculation must be deterministic for the same batch and same rule version.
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

In the first version, the physical SAM indicator will be presented on the **same dashboard context as TAM**, through a dedicated **SAM card**, and not as a standalone screen.

### 15.1 Planned Components
- main card with total physical SAM
- optional comparison with total TAM
- tooltip or help text with summarized calculation memory
- update date indicator
- reference batch indicator
- future possibility of utility/distributor detail view

### 15.2 Expected Behavior
- the SAM card must display the overall physical SAM total
- the card must display the calculation date or reference batch
- the card may display comparative context with TAM
- when interacting with the card, the user may in the future access a detailed view if such functionality is implemented
- while no dedicated screen exists, the visualization must remain summarized on the dashboard

### 15.3 Planned Evolution
In future versions, the indicator may evolve into a dedicated analytical screen with:

- detail by utility/distributor
- filters
- expanded calculation memory
- TAM versus SAM comparison
- export

---

## 16. Calculation Memory

The system must explicitly display:

- indicator definition
- formula/rule used
- execution date
- used batch
- applied business rule

### Example Text
> Physical SAM calculated as the number of unique electrical sets in the ANEEL analytical dataset that satisfy the defined technical, regulatory and operational viability criteria.

### Note
The system will not display the financial value of SAM in this version, since the client did not define an economic calculation for this stage.

---

## 17. Acceptance Criteria

- The system must calculate SAM as a filtered subset of the physical TAM.
- The system must use the electrical set as the analytical unit.
- The system must apply boolean/exclusion filters in the first version.
- The system must consolidate the result by utility/distributor.
- The system must display the overall physical SAM total.
- The system may display comparative context with TAM.
- The system must persist the result in an aggregated structure.
- The calculation must run after dataset updates or on demand.
- The system must register the batch and calculation date.
- The system must display the last load date/time and the batch identifier.
- The read endpoint must return the calculation memory.
- The recalculation endpoint must allow controlled reprocessing.
- The system must not calculate economic SAM in this version.
- The system must not use utilities/distributors as the counting unit.
- Duplicate records must not inflate the indicator.
- The calculation must use only public operational data stored in MongoDB.
- The API must be available through FastAPI with automatic documentation.

---

## 18. Consolidated Client Decisions

- SAM answers the question: “Where does it make sense and is it viable to sell?”
- The first version will use the same analytical level as TAM.
- The analytical unit will be the electrical set.
- The result will be a filtered count, not a weighted score.
- No economic SAM will be calculated in this version.

---

## 19. Known Technical Risks

- incomplete viability fields may reduce the reliability of the SAM filter
- future changes in eligibility rules may require revision of the calculation rule
- inconsistencies across batches may affect filter reproducibility
- comparison between TAM and SAM may require careful explanation to avoid interpretation errors

---

## 20. Future Evolution

Planned future evolutions:

- economic SAM
- weighted viability rules
- commercial prioritization scoring
- more refined operational filters
- comparison between multiple rule sets
- future segmentation by `network_type`
- deeper use of `ARE_LOC` as an operational business filter

---

## 21. Final Technical Notes

The choice of using the **same electrical set level as TAM** in this version was adopted for three main reasons:

- maintaining analytical consistency with the Sprint 2 TAM calculation
- reducing implementation complexity
- enabling a direct comparison between total possible market and accessible market

This approach enables a technically consistent first delivery, with traceability, persistence and future evolution toward more refined accessibility rules.

The architectural separation between **MongoDB** for public operational data and **PostgreSQL** for sensitive data reduces improper coupling, simplifies LGPD compliance and makes it explicit that SAM calculation belongs exclusively to the public analytical layer.

---

## 22. Artifact References

| Artifact | Description | Link | Status |
|---|---|---|---|
| Main Dashboard | Context where the physical SAM card will be displayed | _insert artifact link when available_ | In definition |
| SAM Card on Dashboard | Summarized display of the physical SAM indicator | N/A | Not yet designed |
| Detailed SAM Screen | Future analytical view of the indicator | N/A | Not defined |