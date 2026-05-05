## 1. User Story

As a commercial analyst, I want a SAM indicator, in order to estimate the accessible market for the product based on the available analytical data.

---

## 2. Related Requirements

- RF08 — SAM Calculation
- RF04 — Physical TAM Calculation
- RF01 — ETL Pipeline
- RNF05 — Post-Load Consistency

---

## 3. Functional Objective

Provide a first version of the SAM indicator using the available ANEEL analytical data and the current backend calculation.

The objective of this functionality is to allow the user to:

- view an estimated accessible market indicator
- compare SAM with the broader TAM context when available
- support commercial analysis
- use available public operational data as the calculation basis

In this version, SAM is delivered as an MVP indicator calculated from available data. Advanced eligibility filters, formal subset validation from TAM, persisted aggregates, detailed traceability and calculation memory are considered future evolutions.

---

## 4. Consolidated Interpretation

The SAM answers the question:

> “Where does it make sense and is it viable to sell?”

For the current delivery, the implementation focuses on providing an initial accessible-market estimate using the data already available in the system.

The delivered version should be interpreted as a first analytical approximation of SAM, not as a complete commercial eligibility engine.

Therefore, this version prioritizes:

- availability of the SAM total
- backend calculation through existing endpoints
- frontend display of the indicator
- use of available operational/analytical data

Items such as explicit TAM-subset validation, operational filters, technical filters, losses-based filters, batch traceability and persisted SAM aggregates are future improvements.

---

## 5. First Version Scope

This version includes:

- calculation of a SAM total
- use of available analytical data
- backend endpoint for retrieving the SAM value
- frontend display of the SAM indicator
- optional comparison with TAM when available

This version does not include:

- explicit calculation starting from a persisted TAM base
- persisted SAM aggregate structure
- formal technical filters by voltage or infrastructure
- operational filter such as `ARE_LOC != dense urban`
- losses as a mandatory filter
- detailed breakdown by distributor
- formal calculation memory
- formal traceability with batch, load date and rule version
- dedicated `/analytics/sam` endpoint
- dedicated `/analytics/sam/recalculate` endpoint
- economic SAM
- weighted scoring model
- predictive or statistical model

---

## 6. Business Rules

- SAM represents an estimated accessible market according to the current available data.
- The calculation must use public operational/analytical data.
- The calculation must not include financial conversion.
- The calculation must not use commercial pricing logic.
- The calculation must not use Machine Learning or forecasting.
- The result must be presented as a summarized indicator.
- Advanced eligibility rules are not mandatory in this MVP.
- Missing fields for future filters must not block the current SAM calculation.
- Distributor-level breakdown is not mandatory in this version.

---

## 7. Technical Definition of the Calculation

### 7.1 Calculation Basis

The calculation uses the available analytical data currently accessible by the backend.

In the current implementation, SAM may be calculated from available annual summaries and distribution indicator data.

### 7.2 Main Metric

The main metric is:

```text
SAM_FISICO_TOTAL
```

### 7.3 MVP Calculation Rule

The MVP calculation estimates SAM from the available data according to the current backend rule.

Example:

```text
SAM_FISICO_TOTAL = calculated accessible market total from available analytical records
```

This version does not require a formal boolean eligibility chain such as voltage, infrastructure, operational area or losses.

---

## 8. Technical Assumptions

- The ANEEL dataset has already been loaded or processed.
- The backend has access to the necessary data sources.
- The frontend consumes the SAM value through the available API.
- The current implementation may calculate SAM in real time.
- Persisted SAM aggregation is not mandatory in this version.
- Formal traceability is planned as a later improvement.

---

## 9. Processing Logic

1. Read the available analytical data.
2. Apply the current SAM calculation rule implemented in the backend.
3. Generate the SAM total.
4. Return the result through the existing endpoint.
5. Display the result in the frontend.
6. Optionally display TAM comparison when available.

---

## 10. Data Source

The data comes from ANEEL and is made available through the processed analytical layer.

### Logical Sources

- `conj.annual_summaries`
- `distribution_indices`
- available analytical data used by the backend

### Minimum Expected Fields

- available fields required by the current SAM calculation
- calculated total
- calculation date/reference when available

---

## 11. Endpoints

### Existing Endpoint

The current implementation uses:

```text
GET /tam-sam/sam
```

This endpoint returns the SAM value according to the current backend calculation.

Dedicated analytical endpoints may be created in a future version.

---

## 12. Presentation Structure

In this version, the SAM indicator may be presented as a summarized dashboard indicator or card.

### Expected Behavior

- the user must be able to view the SAM total
- the value must come from the backend
- the indicator must support commercial analysis
- comparison with TAM may be shown when available
- detailed filtering and drill-down are not mandatory in this version

---

## 13. Acceptance Criteria

- The system must calculate and return a SAM value.
- The system must use available analytical data.
- The system must expose the SAM value through the backend.
- The frontend must be able to display the SAM indicator.
- The system may compare SAM with TAM when available.
- The system must not calculate economic SAM in this version.
- The system must not require persisted SAM aggregation in this version.
- The system must not require formal technical filters in this version.
- The system must not require losses as a mandatory SAM filter in this version.
- The system must not require distributor-level breakdown in this version.
- The system must not require detailed calculation memory in this version.
- The system must not require formal batch traceability in this version.

---

## 14. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- SAM as an explicit subset of a persisted TAM calculation
- persisted SAM aggregate collection/table
- technical filters by voltage
- technical filters by infrastructure/application context
- operational filter using `ARE_LOC`
- losses as a filter or prioritization support
- traceability by batch, load date and rule version
- breakdown by distributor
- endpoint `/analytics/sam`
- endpoint `/analytics/sam/recalculate`
- detailed calculation memory
- controlled administrative recalculation
- weighted eligibility score
- economic SAM

---

## 15. Future Evolution

Future versions may include:

- formal SAM subset calculation based on validated TAM
- persisted SAM aggregate
- technical eligibility filters
- operational filters using `ARE_LOC`
- losses-based support criteria
- distributor-level breakdown
- calculation memory
- batch and load traceability
- controlled recalculation endpoint
- dedicated analytical endpoint
- dedicated SAM screen
- TAM versus SAM detailed comparison
- export of SAM details
- weighted commercial prioritization score

---

## 16. Final Technical Notes

This version delivers a functional MVP of the SAM indicator using the current backend calculation and available analytical data.

The advanced items related to explicit TAM-subset validation, persisted aggregation, technical filters, operational filters, losses, distributor breakdown, traceability and calculation memory are classified as future evolutions, not mandatory scope for the current delivery.

---

## 22. Artifact References

| Artifact | Description | Link | Status |
|---|---|---|---|
| Main Dashboard | Context where the physical SAM card will be displayed | _insert artifact link when available_ | In definition |
| SAM Card on Dashboard | Summarized display of the physical SAM indicator | N/A | Not yet designed |
| Detailed SAM Screen | Future analytical view of the indicator | N/A | Not defined |