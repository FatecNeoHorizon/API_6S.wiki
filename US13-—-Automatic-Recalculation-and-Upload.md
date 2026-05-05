## 1. User Story

As a data analyst, I want the system to automatically load updated analytical data, so that the platform can keep its indicators and analyses based on the most recent available information.

---

## 2. Related Requirements

- RNF05 — Post-Load Consistency and Traceability
- RF01 — ETL Pipeline and Data Availability
- RNF01 — Database Query Performance
- RNF02 — Application Startup and Stability

---

## 3. Functional Objective

Provide an automatic data upload mechanism that allows the platform to ingest updated analytical datasets and make them available for indicator calculation and visualization.

The objective of this functionality is to allow the system to:

- receive or execute data upload automatically
- process updated analytical data
- store the loaded data in the appropriate database
- make the updated data available to backend services
- support updated dashboard indicators and analytical views
- maintain basic traceability of the load execution

This functionality focuses on keeping the analytical base updated through an automated upload/data load flow.

---

## 4. Consolidated Interpretation

This story represents the mechanism responsible for updating the analytical data layer used by the platform.

The goal is to ensure that the system can receive new data loads and make them available for analysis without depending exclusively on manual database manipulation.

The first version prioritizes a practical and reliable upload process, connected to the existing ETL and data persistence structure.

---

## 5. First Version Scope

This version includes:

- automatic or backend-triggered data upload
- processing of uploaded analytical data
- storage of processed data in the analytical database
- update of datasets used by indicators
- basic load execution metadata when available
- use of the updated data by existing analytical endpoints
- preparation for future post-load recalculation automation

This version does not include:

- full external orchestration platform
- advanced scheduling dashboard
- complex data dependency graph
- real-time streaming ingestion
- predictive data validation
- advanced monitoring interface

---

## 6. Business Rules

- The system must support loading updated analytical data.
- Uploaded data must be processed before being used by analytical views.
- The loaded data must be stored in the correct analytical persistence layer.
- The backend must be able to consume the updated data after upload.
- The upload flow must avoid corrupting existing analytical data.
- The system may keep basic load metadata, such as execution date/time.
- The first version may use a simple automated or backend-triggered upload process.
- The data upload process must support future integration with indicator recalculation.

---

## 7. Technical Definition

### 7.1 Upload Trigger

The first version may support upload through:

- backend-triggered process
- internal script/job
- automated execution configured in the application environment

### 7.2 Loaded Data

The upload process is responsible for making updated analytical datasets available to the system.

Examples of datasets:

- continuity indicators
- distribution indicators
- electrical set data
- loss or market-related analytical data, when available

### 7.3 Storage

The processed data must be stored in the analytical data layer.

Expected storage:

- `MongoDB` for public ANEEL/BDGD analytical data

Sensitive user data remains outside this flow.

### 7.4 Metadata

When available, the system may record:

```text
data_ultima_carga
status_carga
origem_arquivo
mensagem_execucao
```

Additional metadata such as batch identifier may be added as an evolution.

---

## 8. Technical Assumptions

- The data source is already known and compatible with the ETL process.
- The system has an ETL or processing routine capable of preparing the uploaded data.
- Public analytical data is stored separately from sensitive user data.
- Backend services consume the processed analytical data.
- The first version prioritizes reliable loading over advanced orchestration.
- Future versions may add stronger batch control and automatic recalculation.

---

## 9. Processing Logic

1. Start the automatic or backend-triggered upload process.
2. Read the source file or configured data source.
3. Validate that the source data is available.
4. Process the data through the existing transformation rules.
5. Store the processed records in the analytical database.
6. Register basic execution metadata when available.
7. Make the updated data available to backend analytical endpoints.
8. Allow dashboards and indicators to consume the refreshed data.

---

## 10. Data Source

The upload process uses public analytical data sources.

### Logical Sources

- ANEEL/BDGD source files
- processed analytical datasets
- distribution indicator files
- continuity indicator files
- loss indicator files, when available

### Minimum Expected Metadata

- source reference
- upload or processing date/time
- execution status, when available

---

## 11. Endpoints or Jobs

This functionality may be implemented through backend jobs, scripts or internal services.

### Possible Job

```text
automatic-data-upload-job
```

Responsible for loading and processing updated analytical data.

### Possible Internal Endpoint

```text
POST /data/upload
```

Triggers upload or ingestion when exposed internally.

### Possible Status Endpoint

```text
GET /data/upload/status
```

Returns the latest upload execution status when implemented.

The exact route names may follow the backend structure adopted by the project.

---

## 12. Presentation Structure

This functionality does not require a dedicated user screen in the first version.

### Expected Behavior

- analytical views must use the latest loaded data available in the backend
- dashboards should reflect updated data after successful upload and processing
- when available, the interface may show last load date/time
- upload execution details may remain internal in this version

---

## 13. Acceptance Criteria

- The system must support automatic or backend-triggered upload of analytical data.
- The system must process uploaded data before analytical use.
- The system must store processed analytical data in the correct persistence layer.
- The backend must be able to consume the updated data after upload.
- The dashboard and analytical endpoints must use the updated dataset.
- The system may register the upload date/time when available.
- The upload flow must not involve sensitive user data.
- The system must maintain separation between public analytical data and sensitive data.
- The system must not require a dedicated upload management screen in this version.
- The system must not require an external orchestration platform in this version.

---

## 14. Out of Scope for This Version

- upload management dashboard
- external orchestration platform
- real-time streaming ingestion
- full batch governance
- advanced source monitoring
- complex dependency graph
- automatic rollback interface
- predictive data validation
- user-facing upload history screen

---

## 15. Future Evolution

Future versions may include:

- scheduled upload configuration
- upload status screen
- batch identifier and active batch control
- last load date/time visible in all dashboards
- automatic indicator recalculation after upload
- failure notification
- rollback to previous valid batch
- detailed upload execution logs
- upload history endpoint
- data quality validation report

---

## 16. Final Technical Notes

This story defines the automatic data upload foundation for the analytical platform.

The first version focuses on enabling updated public analytical data to be loaded, processed and made available to backend services and dashboards. This keeps the platform ready for future improvements such as batch traceability, scheduled ingestion and automatic post-load recalculation.

---

## 17. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| Reprocessing Job | Backend / Process | Automatic or internal trigger for post-load recalculation | N/A | In definition |
| Batch Traceability Metadata | Data / Process | Reference batch and load metadata used in recalculation | N/A | Existing foundation |
| Recalculation Status Exposure | Functional | Interface support for showing load date and active batch | N/A | In definition |