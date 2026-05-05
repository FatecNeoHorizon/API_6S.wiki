Sim. Seguem **duas histórias separadas**, uma para **US03 TAM** e outra para **US10 SAM**, já reescritas para tratar os itens mais avançados como **evolução futura**, não como débito da entrega.

## US03 — TAM Físico

```md
# US03 — Indicador de TAM Físico

## 1. User Story

As a commercial analyst, I want to calculate the physical TAM for sensor installation, in order to estimate the maximum universe of monitorable points based on the available ANEEL data.

---

## 2. Related Requirements

- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Functional Objective

Provide a first version of the physical TAM indicator using the ANEEL analytical data available in the system.

The objective of this functionality is to allow the user to:

- estimate the maximum universe of monitorable points
- view the total TAM value
- support commercial analysis with a quantitative market indicator
- use processed public ANEEL data as the calculation source

In this version, the TAM is calculated using the available continuity/distribution dataset and existing backend endpoints. Advanced traceability, active batch control, detailed calculation memory and persisted aggregate structures are considered future evolutions.

---

## 4. Consolidated Interpretation

The physical TAM answers the question:

> “Where could the sensor fit?”

For the current delivery, the implementation focuses on providing a practical first indicator of the total technical universe available in the dataset.

The delivered version should be interpreted as an MVP TAM indicator, not as a full enterprise analytical calculation engine.

Therefore, this version prioritizes:

- availability of the TAM total
- use of the existing processed dataset
- backend calculation through the current service
- dashboard consumption by the frontend

Items such as active reference batch, formal calculation memory, administrative recalculation and persisted aggregate structures are future improvements.

---

## 5. First Version Scope

This version includes:

- calculation of the physical TAM total
- use of available ANEEL/distribution data
- backend endpoint for retrieving the TAM value
- backend endpoint for triggering calculation
- display of the TAM indicator in the application
- calculation date or execution reference when available

This version does not include:

- active batch selection as a mandatory calculation rule
- detailed calculation memory
- formal traceability with `lote_referencia`, `data_ultima_carga` and `regra_calculo_versao`
- persisted aggregate collection/table for TAM
- administrative recalculation control
- dedicated `/analytics/tam` endpoint
- dedicated `/analytics/tam/recalculate` endpoint
- detailed breakdown by distributor as mandatory scope
- economic TAM
- SAM calculation
- operational or commercial feasibility filters

---

## 6. Business Rules

- TAM represents the maximum available technical universe according to the current dataset.
- The calculation must use available public operational data.
- The calculation must not consider:
  - sensor cost
  - commercial strategy
  - financial feasibility
  - sales prioritization
  - operational exclusions
- The result must represent a total count based on available analytical records.
- The calculation must avoid intentional duplication when possible according to the available identifier.
- Missing advanced metadata must not block the MVP calculation.
- Batch-level traceability is not mandatory in this version.

---

## 7. Technical Definition of the Calculation

### 7.1 Calculation Basis

The calculation uses the available records from the processed ANEEL/distribution dataset.

### 7.2 Main Metric

The main metric is:

```text
TAM_FISICO_TOTAL
```

### 7.3 MVP Calculation Rule

The MVP calculation is based on counting available monitorable units or available analytical references in the dataset.

Example:

```text
TAM_FISICO_TOTAL = COUNT(available analytical records or monitorable unit references)
```

When a stable unit identifier is available, the calculation may use distinct counting.

Example:

```text
TAM_FISICO_TOTAL = COUNT(DISTINCT available_monitoring_unit_id)
```

In the current implementation, the calculation uses the available fields from `distribution_indices`.

---

## 8. Technical Assumptions

- The ANEEL dataset has already been loaded into the system.
- The backend has access to the processed data.
- The frontend consumes the TAM value through the available API.
- The current implementation may calculate the value directly from the operational collection.
- The calculation is sufficient for MVP analytical display.
- Full batch/version governance is planned as a later improvement.

---

## 9. Processing Logic

1. Read the available processed data.
2. Identify the available unit/reference used for TAM counting.
3. Calculate the TAM total.
4. Return the total through the backend endpoint.
5. Display the result in the frontend.
6. Show calculation date/reference when available.

---

## 10. Data Source

The data comes from ANEEL and is made available after processing.

### Logical Sources

- `distribution_indices`
- available processed analytical data

### Minimum Expected Fields

- available unit/reference identifier
- calculation date or execution reference, when available

---

## 11. Endpoints

### Existing Endpoint

The current implementation uses:

```text
GET /tam-sam/tam
```

This endpoint returns the calculated TAM value.

### Existing Calculation Endpoint

```text
POST /tam-sam/calculate
```

This endpoint triggers the TAM/SAM calculation process according to the current implementation.

Dedicated analytical endpoints may be created in a future version.

---

## 12. Presentation Structure

In this version, the TAM indicator may be presented as a summarized dashboard indicator or card.

### Expected Behavior

- the user must be able to view the physical TAM total
- the value must come from the backend
- the displayed value must support commercial analysis
- detailed drill-down is not mandatory in this version

---

## 13. Acceptance Criteria

- The system must calculate and return a physical TAM value.
- The system must use available processed ANEEL data.
- The system must expose the TAM value through the backend.
- The frontend must be able to display the TAM indicator.
- The calculation must not include financial conversion.
- The calculation must not require SAM filters.
- The calculation must not require formal active-batch governance in this version.
- The calculation must not require detailed calculation memory in this version.
- The calculation must not require persisted aggregate structures in this version.

---

## 14. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- calculation strictly based on active reference batch
- formal calculation memory with formula, filters and explanation
- `lote_referencia`
- `data_ultima_carga`
- `regra_calculo_versao`
- endpoint `/analytics/tam`
- endpoint `/analytics/tam/recalculate`
- controlled administrative recalculation
- persisted TAM aggregate structure
- detailed breakdown by distributor
- audit trail for calculation execution

---

## 15. Future Evolution

Future versions may include:

- active batch selection
- formal calculation memory
- persisted TAM aggregate
- controlled recalculation endpoint
- administrative recalculation permissions
- traceability by batch and load date
- distributor-level breakdown
- dedicated analytical endpoint
- dedicated TAM screen
- export of TAM details
- comparison between TAM and SAM

---

## 16. Final Technical Notes

This version delivers a functional MVP of the physical TAM indicator using the available backend and processed ANEEL dataset.

The advanced items related to traceability, persistence, batch governance, recalculation control and detailed calculation memory are classified as future evolutions, not mandatory scope for the current delivery.

---

## 17. Artifact References

| Artifact | Description | Link | Status |
|---|---|---|---|
| Main Dashboard | Context where the physical TAM card will be displayed | _insert artifact link when available_ | In definition |
| TAM Card on Dashboard | Summarized display of the physical TAM indicator | N/A | Not yet designed |
| Detailed TAM Screen | Future analytical view of the indicator | N/A | Not defined |