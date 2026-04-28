## 1. User Story
As a commercial analyst, I want a geographic visualization (heatmap), in order to visually identify priority regions for commercial outreach.

---

## 2. Related Requirements
- RF09 — Geographic Visualization and Analytical Heatmap
- RF06 — Analytical Criticality Ranking and Sorting
- RF03 — Continuity and Loss Indicators Dashboard
- RF01 — ETL Pipeline and Data Versioning
- RNF01 — Database Query Performance
- RNF03 — Responsiveness and Compatibility
- RNF08 — Support for Geospatial and Large-Volume Data

---

## 3. Functional Objective

Provide a **geographic analytical visualization** that allows users to identify priority regions for commercial outreach through an interactive heatmap based on electrical network indicators and criticality rules.

In the first version, the heatmap will use **polygon-based aggregation by electrical set (`CONJ`)**, instead of rendering low-voltage street meshes or highly granular network segments.

The objective of this functionality is to allow the user to:

- visualize priority geographic areas
- switch between DEC, FEC, Losses and Criticality views
- compare regions based on network indicators
- inspect details of a selected geographic unit
- support commercial and technical prioritization with a spatial layer

This functionality is part of the **strategic visualization scope of Sprint 3**, complementing analytical dashboards and rankings with a geographic perspective.

---

## 4. Consolidated Interpretation

Although the UI reference initially suggests a map by state, the analytical implementation of the first version will be based on **CONJ polygons**, since this is the geographic aggregation level that best balances analytical value, browser performance and consistency with the available BDGD/ANEEL dataset.

The map must therefore be understood as a **geographic analytical layer by electrical subset**, not as:

- a state-only choropleth
- a low-voltage street map
- a point-by-point network rendering

The functional logic is:

- **DEC and FEC relative to their limits** as the main analytical basis
- **Criticality** as the default prioritization mode
- **Losses** as an alternative analytical mode
- **CONJ polygons** as the visual aggregation strategy

This means the feature is not only a map, but an **interactive spatial analysis layer** for regional prioritization.

---

## 5. First Version Scope

This version includes:

- interactive heatmap by **CONJ polygons**
- indicator tabs for:
  - DEC
  - FEC
  - Losses
  - Criticality
- criticality legend
- hover tooltip
- side panel with selected subset details
- scrollable side list of all subsets/regions
- advanced filters
- export of the current visualization
- zoom controls
- traceability by batch and load date

This version does **not** include:

- low-voltage street-level rendering
- rendering of millions of individual points
- detailed feeder/segment navigation
- predictive heatmap
- route planning for field operation
- state-level map as the primary analytical unit

---

## 6. Business Rules

### 6.1 Main Indicator Basis
The map must support the following analytical modes:

- `DEC`
- `FEC`
- `Losses`
- `Criticality`

### 6.2 Default Analytical Mode
The default map mode in the first version should be:

- `Criticality`

### 6.3 Geographic Unit
The first version must use:

- `CONJ` polygons / electrical subsets

### 6.4 Criticality Interpretation
Criticality must be derived primarily from:

- DEC against target
- FEC against target

Losses may reinforce analysis, depending on the selected map mode.

### 6.5 Interaction Rules
- hovering over a polygon must show summarized information
- clicking a polygon must open the side detail panel
- switching tabs must update the map coloring and displayed metric
- advanced filters must refine the current visualization
- export must respect the active map mode and filters

### 6.6 General Rules
- all displayed values must respect the selected period
- each polygon must represent one analytical unit only once
- the active reference batch must be consistent across the map session
- the first version must prioritize readability and performance over excessive geographic detail

---

## 7. Technical Definition of the Visualization

### 7.1 Geographic Unit
The main geographic unit for the first version will be:

- `CONJ` polygons / electrical subsets

### 7.2 Main Analytical Inputs
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`, when applicable
- derived criticality classification

### 7.3 Criticality Basis
The recommended first-version logic is:

- calculate DEC status
- calculate FEC status
- derive final criticality from the worst condition
- paint polygons according to the resulting criticality

### 7.4 Percentage Against Target
```text
PERCENTUAL_DEC = dec_apurado / meta_dec
PERCENTUAL_FEC = fec_apurado / meta_fec
```

### 7.5 Base Classification by Indicator
```text
IF percentual <= 0.50 → Compliant
IF percentual > 0.50 AND percentual <= 1.00 → Warning
IF percentual > 1.00 → Critical
```

### 7.6 Final Criticality Rule
Example of first-version rule:

```text
IF status_dec = "critical" OR status_fec = "critical" → criticality = "high"
IF status_dec = "warning" OR status_fec = "warning" → criticality = "medium"
IF status_dec = "compliant" AND status_fec = "compliant" → criticality = "low"
```

### 7.7 Color Strategy
Suggested visual interpretation:

```text
low criticality → green
medium criticality → orange
high criticality → red
```

### 7.8 Aggregation Rule
Each polygon must receive the aggregated value for the selected indicator and period.

Examples:
```text
DEC_POLIGONO = AVG(dec_apurado)
FEC_POLIGONO = AVG(fec_apurado)
PERDAS_POLIGONO = AVG(perdas_totais)
```

### 7.9 Recommended MVP Strategy
For the MVP, the most stable implementation is:

1. load CONJ polygons
2. join analytical values by subset identifier
3. calculate DEC/FEC-based criticality
4. render polygons with the active indicator mode
5. support interaction through tooltip, side panel and filters

---

## 8. Technical Assumptions

- the ANEEL dataset has already been processed through ETL
- the CONJ geographic layer is available and valid
- DEC and FEC indicators are available by analytical geographic unit
- the map will be implemented with **Leaflet integrated into React via react-leaflet**
- public operational data is stored in MongoDB
- the backend will be exposed via FastAPI
- the selected period and active batch must be respected consistently
- the first version must prioritize browser performance and readability

---

## 9. Processing Logic

1. Read the CONJ geographic layer.
2. Read the analytical indicators for the active reference batch.
3. Apply the selected period.
4. Select the required fields:
   - subset identifier
   - geometry
   - DEC
   - FEC
   - DEC target
   - FEC target
   - losses, when applicable
   - network type
   - batch
5. Join analytical values to the polygon layer.
6. Calculate the criticality when the active map mode is `Criticality`.
7. Build the map payload with geometry, indicator values and classification.
8. Return the structured data for frontend rendering.
9. Record:
   - period
   - batch
   - date/time
   - active indicator mode

---

## 10. Data Source

The data comes from ANEEL and must be made available after ETL.

### Logical Sources
- `municipalities` / `CONJ`
- `distribution_indices`
- `energy_losses_tariff`, when applicable
- batch/import metadata

### Minimum Expected Fields
- geographic subset identifier
- polygon geometry
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`, when applicable
- `network_type`
- `lote_importacao`
- `data_referencia`

---

## 11. Data Model

### 11.1 Input Analytical Base
Fields used:
- `conj_id` or equivalent subset identifier
- geometry
- `dec_apurado`
- `fec_apurado`
- `meta_dec`
- `meta_fec`
- `perdas_totais`
- `network_type`
- `lote_importacao`
- `data_referencia`

### 11.2 Suggested Aggregated Structure
#### `heatmap_criticality`
- `id`
- `data_calculo`
- `lote_referencia`
- `periodo_inicio`
- `periodo_fim`
- `indicador_ativo`
- `regra_calculo_versao`
- `resultado_json`
- `status_calculo`

#### `heatmap_criticality_item`
- `id`
- `heatmap_id`
- `conj_id`
- `dec_apurado`
- `fec_apurado`
- `perdas_totais`
- `criticality`
- `geometry`
- `network_type`

---

## 12. Endpoints

### 12.1 GET `/analytics/heatmap`
Returns the geographic analytical layer for the selected context.

#### Expected Response
- polygon geometry
- subset identifier
- DEC
- FEC
- losses, when applicable
- criticality
- active indicator mode
- applied period
- reference batch

### 12.2 GET `/analytics/heatmap/summary`
Returns summarized values for legend, cards or support information.

#### Expected Response
- total polygons
- distribution by criticality
- active indicator
- period
- batch

### 12.3 POST `/analytics/heatmap/recalculate`
Recalculates the heatmap analytical layer for the informed batch and period, when needed.

---

## 13. Screen Structure

### 13.1 Route
- `/heatmap`

### 13.2 Access
- all authenticated profiles

### 13.3 Main Components
- indicator tabs:
  - DEC
  - FEC
  - Losses
  - Criticality
- interactive heatmap
- criticality legend
- hover tooltip
- side panel with selected subset details
- scrollable side list of all subsets/regions
- advanced filters button
- export button
- zoom controls

### 13.4 Hover Tooltip
The tooltip must show, at minimum:
- subset/state/region name
- DEC
- FEC
- criticality level

### 13.5 Side Panel — Selected Area
The side panel must show:
- selected subset/region name
- region
- criticality
- DEC
- FEC
- optional losses
- `View Details` button

### 13.6 Auxiliary List
A scrollable side list must display all subsets/regions with at least one summarized analytical indicator.

### 13.7 Expected Behavior
- the map must load with the default `Criticality` mode
- switching tabs must update the displayed indicator
- hovering must show quick tooltip information
- clicking must open the side detail panel
- `View Details` must allow deeper analysis in future expansions
- advanced filters must refine the visualization
- export must respect the current state of the map
- zoom controls must allow geographic navigation

---

## 14. Filters

The system must allow:

- `7 days`
- `30 days`
- `90 days`
- `1 year`
- `custom`

Additional filters:
- indicator:
  - DEC
  - FEC
  - Losses
  - Criticality
- network type
- utility, when applicable

---

## 15. Search Field

When applicable, the system may allow search by:

- subset identifier
- region name
- utility name

The search must:
- highlight or filter the relevant geographic unit
- integrate with the current analytical filters

---

## 16. Presentation Format

- polygon-based geographic visualization
- color-coded criticality display
- interactive tooltip with summarized analytical data
- side panel with details of the selected unit
- scrollable list of all units
- legend explaining the active color scale
- support for analytical switching between DEC, FEC, Losses and Criticality

---

## 17. Acceptance Criteria

- The system must render the map using aggregated CONJ polygons.
- The first version must not use low-voltage street-level mesh as the primary visual layer.
- The system must support tabs for DEC, FEC, Losses and Criticality.
- The system must calculate and display criticality based on DEC and FEC.
- The system must show tooltip information on hover.
- The system must open a side detail panel on click.
- The system must support export of the current visualization.
- The map must respect the selected period.
- The map must support filtering by network type.
- The system must return a consistent geospatial payload for the frontend.
- The visualization must remain usable and readable in the browser.
- The system must record the batch and load context used in the visualization.
- The first version must not use predictive models for map rendering.

---

## 18. Consolidated Client Decisions

- the geographic visualization is necessary
- the map must help identify critical regions for commercial outreach
- the first version should use aggregated polygons instead of low-voltage street mesh
- DEC/FEC against their limits will be the main analytical basis
- criticality may be incorporated as the main visual mode

---

## 19. Future Evolution

- integration with analytical criticality ranking
- more detailed geographic drill-down
- additional network layers
- commercial overlays with TAM/SAM
- predictive heatmap
- hybrid polygon + network visualization
- richer navigation between geographic levels

---

## 20. Final Technical Notes

This story represents a **geographic analytical layer for prioritization**, based on DEC/FEC and criticality, using polygon aggregation to ensure performance and readability.

The UI documentation helped define the expected interactions and components, while the implementation decision remains aligned with the project’s analytical model by using **CONJ polygons** instead of state-only or street-level rendering.

---

## 21. Known Technical Risks

- mismatch between polygon layer and analytical identifiers may break joins
- inconsistent target values may affect criticality coloring
- overly complex filters may reduce map clarity
- future demand for finer geographic detail may require structural rework

---

## 22. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Heatmap Screen | UI | Interactive geographic visualization with tabs, tooltip, side panel and export | [UI-DESIGN.md#4-heatmap](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#4-heatmap) | Validated reference |
| CONJ Polygon Layer | Data Layer | Geographic polygon base used for aggregation | N/A | In definition |
| Heatmap Analytical Layer | Functionality | Aggregated criticality visualization by subset | N/A | In definition |