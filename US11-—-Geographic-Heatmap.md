## 1. User Story

As a commercial analyst, I want the system to provide a geospatial analytical base for future heatmap visualization, so that priority regions can be identified geographically using network indicators.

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

Provide the geospatial foundation required for a future interactive heatmap, using `CONJ` polygons and analytical indicators loaded into MongoDB.

The objective of this functionality is to allow the system to:

- store electrical set geographic polygons
- maintain a geospatial index for map-based queries
- associate DEC/FEC indicators with geographic units
- associate annual summaries or limits with `CONJ` records
- prepare the data layer for future polygon-based heatmap rendering
- support future criticality visualization based on continuity indicators

This version focuses on the backend data foundation. The interactive frontend map, heatmap endpoint and visual analytical controls may be implemented as the next layer.

---

## 4. Consolidated Interpretation

This story represents the geographic data foundation for the platform’s analytical heatmap.

The system uses `CONJ` polygons as the initial geographic aggregation unit because this level is compatible with the available ANEEL/BDGD data and provides a practical balance between analytical value and browser performance.

The first version establishes:

- `CONJ` polygon storage in MongoDB
- geospatial indexing
- GDB-based geographic ingestion
- DEC/FEC indicators associated with `CONJ`
- annual summaries associated with `CONJ`
- public analytical data separated from sensitive user data

This prepares the platform for a future interactive heatmap screen with polygon coloring, tooltip, side panel and criticality rules.

---

## 5. First Version Scope

This version includes:

- MongoDB collection for `CONJ` geographic records
- storage of:
  - `code`
  - `name`
  - `geometry`
  - `distribution_indices`
  - `annual_summaries`
- geospatial index on `conj.geometry`
- ETL loading of `CONJ` geometry from GDB
- ETL population of annual summaries
- ETL association of DEC/FEC indicators with `CONJ`
- public geospatial data storage in MongoDB
- preparation for future map rendering and heatmap API

This version does not include:

- frontend `/heatmap` route
- interactive map rendering
- Leaflet or react-leaflet integration
- endpoint `/analytics/heatmap`
- endpoint `/analytics/heatmap/summary`
- endpoint `/analytics/heatmap/recalculate`
- criticality calculation for map coloring
- losses mode integrated into the map
- tooltip and side detail panel
- map export
- advanced filters
- batch/load metadata display in the map

---

## 6. Business Rules

- The heatmap foundation must use public ANEEL/BDGD data.
- Geospatial analytical data must be stored in MongoDB.
- Sensitive user data must not participate in this functionality.
- The primary geographic unit for the heatmap foundation is `CONJ`.
- Each `CONJ` record must preserve its geographic geometry when available.
- DEC/FEC indicators may be associated with `CONJ` records.
- Annual summaries or limits may be associated with `CONJ` records.
- The data structure must support future polygon-based visualization.
- Losses may be integrated later if a reliable join with geographic units is defined.
- Criticality may be calculated later from DEC/FEC values and available limits.

---

## 7. Technical Definition

### 7.1 Geographic Unit

The main geographic unit is:

```text
CONJ
```

Representing electrical set polygons.

### 7.2 Stored Geographic Fields

Minimum expected fields:

```text
code
name
geometry
```

### 7.3 Analytical Fields

The `CONJ` structure may contain or reference:

```text
distribution_indices
annual_summaries
```

These support future analysis using DEC, FEC and regulatory limits.

### 7.4 Geospatial Index

The collection must support geospatial access through an index on:

```text
conj.geometry
```

### 7.5 Future Criticality Basis

Future criticality calculation may use:

```text
PERCENTUAL_DEC = dec_apurado / meta_dec
PERCENTUAL_FEC = fec_apurado / meta_fec
```

And classify polygons as:

```text
low
medium
high
```

according to DEC/FEC performance.

---

## 8. Technical Assumptions

- The ANEEL/BDGD data is processed by ETL.
- `CONJ` geometry is available through the GDB ingestion flow.
- Public analytical data is stored in MongoDB.
- DEC/FEC indicators can be associated with `CONJ`.
- Annual summaries can be stored inside or linked to `CONJ`.
- A future heatmap screen can consume this base through a dedicated geospatial endpoint.
- The first version prioritizes data readiness over frontend rendering.

---

## 9. Processing Logic

1. Load the `CONJ` geographic layer from the GDB source.
2. Store each `CONJ` record in MongoDB.
3. Preserve the polygon geometry.
4. Create or maintain the geospatial index.
5. Load or associate DEC/FEC indicators with the corresponding `CONJ`.
6. Load or associate annual summaries and limits with the corresponding `CONJ`.
7. Make the geographic and analytical base available for future heatmap APIs.

---

## 10. Data Source

The data comes from ANEEL/BDGD and is made available through ETL.

### Logical Sources

- GDB `CONJ` layer
- `conj` MongoDB collection
- `distribution_indices`
- `annual_summaries`

### Minimum Expected Fields

- `code`
- `name`
- `geometry`
- DEC/FEC indicators when available
- annual summaries or limits when available

---

## 11. Data Model

### 11.1 `conj` Collection

Expected structure includes:

- `code`
- `name`
- `geometry`
- `distribution_indices`
- `annual_summaries`

### 11.2 Future Heatmap Payload

A future endpoint may return:

- polygon geometry
- subset identifier
- subset name
- DEC
- FEC
- limits
- criticality
- active indicator
- period context

---

## 12. Endpoints

### Current Version

This version does not require a dedicated heatmap endpoint.

The priority is to ensure that the geographic and analytical data foundation exists in MongoDB.

### Future Endpoints

Future versions may include:

```text
GET /analytics/heatmap
GET /analytics/heatmap/summary
POST /analytics/heatmap/recalculate
```

---

## 13. Screen Structure

### Current Version

No dedicated heatmap screen is required in this version.

### Future Route

```text
/heatmap
```

### Future Components

- interactive polygon map
- DEC/FEC/Criticality controls
- legend
- hover tooltip
- selected polygon detail panel
- filters
- search
- export

---

## 14. Filters

The first version does not require frontend filters for the heatmap.

Future versions may include:

- period
- DEC
- FEC
- criticality
- utility
- network type, if available
- region or subset identifier

---

## 15. Acceptance Criteria

### Supported in This Version

- The system must store `CONJ` records in MongoDB.
- The system must preserve `CONJ` polygon geometry.
- The system must maintain a geospatial index on `conj.geometry`.
- The ETL must load `CONJ` geometry from the GDB source.
- The system must associate DEC/FEC indicators with `CONJ` records when available.
- The system must associate annual summaries or limits with `CONJ` records when available.
- The system must keep geospatial analytical data in MongoDB.
- The system must keep sensitive user data outside the geospatial analytical layer.

### Required for Full Heatmap Visualization

- The system must expose a heatmap API payload.
- The system must render a frontend map screen.
- The system must color polygons by selected indicator or criticality.
- The system must calculate criticality from DEC/FEC and limits.
- The system must support tooltip or detail view for selected polygons.
- The system must respect selected period filters.
- The system must define whether losses are included in the map MVP.

---

## 16. Out of Scope for This Version

- interactive `/heatmap` page
- Leaflet/react-leaflet installation
- polygon rendering in the frontend
- tabs for DEC, FEC, Losses and Criticality
- losses integration with `CONJ`
- formal criticality calculation
- tooltip
- side panel
- export
- advanced filters
- map-specific batch/load traceability
- predictive heatmap
- low-voltage street-level rendering

---

## 17. Future Evolution

Future versions may include:

- `/heatmap` frontend route
- React map rendering library integration
- `/analytics/heatmap` endpoint
- `/analytics/heatmap/summary` endpoint
- polygon coloring by DEC
- polygon coloring by FEC
- polygon coloring by criticality
- DEC/FEC versus limit calculation
- losses mode, if join is defined
- tooltip on hover
- detail panel on click
- legend
- search by `CONJ`, region or utility
- period filters
- network type filters, if available
- export of current visualization
- integration with criticality ranking
- TAM/SAM commercial overlays

---

## 18. Final Technical Notes

This story defines the geospatial foundation for the future analytical heatmap.

The current implementation establishes the required data layer by storing `CONJ` polygons, geospatial indexes and associated DEC/FEC analytical information in MongoDB. The next implementation layer is to expose this data through a heatmap API and render it in an interactive frontend map.

---

## 19. Known Technical Risks

- incomplete or invalid polygon geometry may affect map rendering
- inconsistent identifiers may break joins between `CONJ` and indicators
- criticality cannot be displayed until DEC/FEC limits are consistently available
- losses may require a separate join strategy before being mapped
- adding map rendering without simplifying payload size may affect browser performance

---

## 20. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Heatmap Screen | UI | Future interactive geographic visualization with tabs, tooltip, side panel and export | [UI-DESIGN.md#4-heatmap](https://github.com/FatecNeoHorizon/API_6S/blob/main/docs/UI-DESIGN.md#4-heatmap) | Validated reference |
| CONJ Polygon Layer | Data Layer | Geographic polygon base used for future heatmap aggregation | N/A | Existing foundation |
| Heatmap Analytical Layer | Functionality | Future aggregated criticality visualization by subset | N/A | Future evolution |