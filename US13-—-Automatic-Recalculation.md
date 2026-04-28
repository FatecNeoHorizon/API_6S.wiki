## 1. User Story
As a data analyst, I want indicators to be automatically recalculated after each new data load, so that analyses always reflect the most up-to-date information.

---

## 2. Related Requirements
- RNF05 — Post-Load Consistency and Traceability
- RF01 — ETL Pipeline and Data Versioning
- RNF01 — Database Query Performance
- RNF02 — Application Startup and Stability

---

## 3. Functional Objective

Provide an automatic post-load recalculation mechanism so that the platform updates dependent analytical indicators whenever a new valid data load is completed.

The objective of this functionality is to ensure that the system does not rely only on manual recalculation and that the analytical outputs remain synchronized with the latest validated dataset.

This story covers:

- automatic trigger after a valid data load
- recalculation of dependent indicators
- update of reference batch metadata
- update of last load date/time
- traceability of the recalculated analytical context

This functionality is considered an **additional delivery** for Sprint 3 and should only be implemented if time remains after the main committed scope is completed.

---

## 4. Consolidated Interpretation

Currently, recalculation of analytical indicators is performed manually. This story represents an evolution toward **system-driven automatic consistency**, in which the application itself detects or reacts to a newly completed load and updates the affected indicators.

The goal is not to redesign the full ETL pipeline, but to ensure that after a new valid load, the analytical layer is refreshed in a controlled and traceable way.

This functionality must therefore be understood as an **automation and consistency improvement**, not as a new business indicator by itself.

Because it is an extra delivery, the implementation should prioritize a reliable and simple approach rather than a highly optimized orchestration model.

---

## 5. First Version Scope

This version includes:

- automatic detection of a newly completed valid load, or equivalent trigger
- recalculation of the main analytical indicators dependent on the loaded data
- update of:
  - last load date/time
  - reference batch identifier
- persistence of recalculation metadata
- traceability of which batch fed the recalculated indicators

This version does **not** include:

- full orchestration engine for all analytical dependencies
- partial intelligent recalculation by fine-grained dependency graph
- advanced scheduling management UI
- predictive optimization of recalculation paths
- external monitoring platform integration

---

## 6. Business Rules

- Whenever a new valid load is completed, the system must trigger recalculation of the dependent analytical indicators.
- The recalculation must use only the latest valid reference batch.
- The system must update the analytical outputs so that users see data consistent with the latest recalculated state.
- The system must display:
  - the last load date/time
  - the reference batch identifier
- Recalculation must be traceable and reproducible for the same batch.
- The first version may use full recalculation of impacted analytical outputs, rather than partial dependency-aware recalculation.
- If recalculation fails, the system must preserve the previous valid analytical state until a successful recalculation is completed.

---

## 7. Technical Definition

### 7.1 Recalculation Trigger
The preferred first-version trigger is:

- execution automatically after successful completion of a valid load

Alternative fallback strategy, if needed:
- periodic verification of new valid batches and recalculation only when a new one exists

### 7.2 Recalculated Outputs
At minimum, the system should be able to refresh:

- `DEC`
- `FEC`
- losses
- correlated aggregated structures derived from the updated dataset

### 7.3 Recalculation Scope
Recommended first-version behavior:

- recalculate all directly affected indicators for the new batch
- avoid complex selective recalculation logic unless already available in the architecture

### 7.4 Traceability Rule
Each recalculation must be associated with:

- `lote_referencia`
- `data_reprocessamento`
- `status_execucao`
- `regra_reprocessamento_versao`, when applicable

### 7.5 Failure Handling
If recalculation fails:

- the system must preserve the previous valid analytical result
- the failure must be recorded in technical logs
- the invalid partially recalculated state must not become the active analytical state

---

## 8. Technical Assumptions

- The ETL pipeline already supports batch versioning and load traceability.
- The analytical dataset is already persisted and can be reprocessed after load completion.
- The backend is implemented in FastAPI or compatible orchestration services.
- The recalculation must be deterministic for the same batch.
- Public analytical data is stored in MongoDB.
- The process should prioritize reliability and consistency over optimization in the first version.

---

## 9. Processing Logic

1. Detect or receive confirmation that a valid data load has completed.
2. Identify the active reference batch.
3. Trigger the recalculation process for dependent indicators.
4. Recompute the affected analytical structures.
5. Persist the recalculated outputs.
6. Update:
   - last load date/time
   - reference batch identifier
   - recalculation metadata
7. Make the recalculated state available to the interface.
8. If the recalculation fails:
   - preserve the previous valid state
   - log the failure
   - prevent incomplete results from becoming active

---

## 10. Data Source

The recalculation depends on data already processed through ETL.

### Logical Sources
- ETL batch metadata
- analytical indicator datasets
- aggregated dashboard datasets
- loss and continuity structures derived from ANEEL data

### Minimum Expected Metadata
- `lote_importacao`
- `data_referencia`
- `data_ultima_carga`
- analytical output version identifiers

---

## 11. Data Model

### 11.1 Input Reference
The recalculation process must use:
- active analytical base
- latest valid batch metadata
- previously defined aggregation rules

### 11.2 Suggested Reprocessing Metadata Structure
#### `reprocessamento_indicadores`
- `id`
- `lote_referencia`
- `data_reprocessamento`
- `status_execucao`
- `mensagem_execucao`
- `regra_reprocessamento_versao`

#### `reprocessamento_indicadores_item`
- `id`
- `reprocessamento_id`
- `indicador`
- `status_item`
- `updated_at`

---

## 12. Endpoints or Jobs

### 12.1 POST `/analytics/reprocess`
Triggers indicator recalculation manually, when allowed for internal or administrative context.

#### Expected Output
- execution status
- batch used
- recalculation date/time

### 12.2 GET `/analytics/reprocess/status`
Returns the latest recalculation status.

#### Expected Response
- latest batch
- recalculation date/time
- execution status
- active analytical state information

### 12.3 Automatic Background Job
If implemented, the system may trigger the recalculation through an internal background job after successful ETL completion.

---

## 13. Presentation Structure

The interface should make the updated analytical context visible to the user, even if there is no dedicated screen for the recalculation process.

### 13.1 Visible Elements
- last load date/time
- reference batch identifier
- optional recalculation status, when relevant

### 13.2 Expected Behavior
- the user must be able to identify which data load is currently reflected in the analysis
- updated indicators must correspond to the latest valid recalculated batch
- stale analytical outputs should be avoided after successful load completion

---

## 14. Acceptance Criteria

- The system must support automatic recalculation after a valid data load.
- The system must recalculate dependent indicators using the active reference batch.
- The system must update the displayed last load date/time.
- The system must update the displayed reference batch identifier.
- The system must preserve the previous valid analytical state if recalculation fails.
- The system must log recalculation execution and failures.
- The recalculated outputs must be consistent with the latest valid batch.
- The first version may use full recalculation of impacted analytical outputs.

---

## 15. Out of Scope for This Stage

- full dependency graph recalculation engine
- advanced scheduling dashboard
- smart selective recalculation per field/entity
- external orchestration platform integration
- predictive recalculation optimization

---

## 16. Final Technical Notes

This story represents an **automation and consistency improvement layer** for the analytical platform.

Its purpose is to reduce reliance on manual recalculation and ensure that the indicators exposed to users remain synchronized with the most recent valid data load.

Since it is an extra delivery and not part of the main committed sprint scope, the first version should favor:

- deterministic behavior
- simple triggering
- batch traceability
- safe fallback to the last valid state

---

## 17. Known Technical Risks

- uncertainty about the best trigger strategy may delay implementation
- full recalculation may increase processing time
- lack of clear failure handling may expose inconsistent analytical states
- partial recalculation logic may become more complex than planned if introduced too early

---

## 18. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Reprocessing Job | Backend / Process | Automatic or internal trigger for post-load recalculation | N/A | In definition |
| Batch Traceability Metadata | Data / Process | Reference batch and load metadata used in recalculation | N/A | Existing foundation |
| Recalculation Status Exposure | Functional | Interface support for showing load date and active batch | N/A | In definition |