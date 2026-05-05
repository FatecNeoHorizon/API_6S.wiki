# US09 — Previsão DEC/FEC com Modelo de Séries Temporais

## 1. User Story

As a data analyst, I want to generate DEC and FEC forecasts using a Machine Learning model, in order to support analytical evaluation of future continuity indicators.

---

## 2. Related Requirements

- RF05 — Machine Learning-Based Indicator Forecasting
- RNF04 — ML Model Performance Documentation and Validation
- RF01 — ETL Pipeline and Data Availability

---

## 3. Functional Objective

Provide a first version of the forecasting functionality for DEC and FEC indicators using the available historical ANEEL data.

The objective of this functionality is to allow the user to:

- generate forecasts for DEC and FEC
- visualize predicted continuity indicators
- support analytical interpretation of future behavior
- execute or consume model outputs through the backend
- display forecast results in the frontend

In this version, the functionality focuses on generating and displaying DEC/FEC forecasts. Advanced model documentation, full metric catalog, model status classification, versioned training runs and dedicated performance screens are considered future evolutions.

---

## 4. Consolidated Interpretation

The original story describes model performance documentation and validation. However, the delivered MVP focuses primarily on the implementation of a forecasting flow for DEC and FEC.

Therefore, this version should be interpreted as:

- a first operational DEC/FEC forecasting feature
- based on available historical data
- exposed through the current time-series endpoints
- visualized through a forecast chart
- using basic model evaluation metrics when available

This version is not a complete ML governance or model observability module.

Items such as RMSE/MAPE, model status, detailed model documentation, model run versioning, persisted metrics and a dedicated performance screen are future improvements.

---

## 5. First Version Scope

This version includes:

- forecast generation for DEC/FEC indicators
- use of historical time-series data
- backend endpoint for forecasting by unit
- backend endpoint for retraining
- persistence of generated predictions
- frontend visualization of forecasted DEC/FEC values
- basic model metric return when available
- support for analytical preview of future indicators

This version does not include:

- complete metric set with RMSE, MAE and MAPE
- model status classification such as `within standard`, `warning` or `outside standard`
- full model documentation with dataset, variables, version and training period
- versioned model run structure with `model_run_id`
- persistence of metrics and training parameters
- dedicated endpoints `/analytics/ml-model-performance`, `/analytics/ml-forecast` and `/analytics/ml-train`
- dedicated model performance screen
- complete historical vs forecast comparison view
- configurable training/forecast filters in the frontend
- integration of TAM/SAM cards into model validation

---

## 6. Business Rules

- The model must be used to forecast DEC and/or FEC indicators.
- Forecasts are analytical support and must not replace observed values.
- The model must use available historical data.
- The system may return basic performance metrics when available.
- In this MVP, MAE may be used as the initial metric for model evaluation.
- The absence of RMSE or MAPE does not invalidate the first version.
- The forecast visualization must clearly show predicted values.
- Full model governance is not mandatory in this version.

---

## 7. Technical Definition of the Calculation

### 7.1 Modeling Problem

The current implementation treats the problem as:

- time-series forecasting for DEC and/or FEC indicators

### 7.2 Main Variables

Minimum variables used by the model may include:

- historical DEC
- historical FEC
- time reference
- unit or region identifier

### 7.3 Expected Outputs

At minimum, the model must produce forecasted values such as:

```text
DEC forecast
FEC forecast
```

### 7.4 MVP Performance Metric

The MVP may expose a basic error metric, such as:

```text
MAE
```

Additional metrics may be added later.

### 7.5 Forecasting Logic

The model uses available historical values to estimate future DEC/FEC values.

The exact algorithm may evolve without changing the MVP purpose, as long as the system continues to return DEC/FEC forecasts.

---

## 8. Technical Assumptions

- The historical DEC/FEC dataset is available after processing.
- The backend has access to the required time-series data.
- The frontend consumes forecast data through the available API.
- Forecasts may be generated for a selected or predefined unit.
- The current frontend preview may use a fixed unit identifier.
- Generated predictions may be persisted.
- Full model run metadata is planned as future governance.

---

## 9. Processing Logic

1. Read available historical DEC/FEC data.
2. Select the target unit or predefined preview unit.
3. Prepare the time-series input.
4. Generate the forecast.
5. Calculate basic metric information when available.
6. Persist generated predictions when implemented.
7. Return forecast values to the frontend.
8. Display the forecast chart.

---

## 10. Data Source

The data originates from ANEEL and is made available after processing.

### Logical Sources

- `distribution_indices`
- available time-series data
- persisted predictions, when available

### Minimum Expected Fields

- unit or regional identifier
- time reference
- DEC value
- FEC value

---

## 11. Endpoints

### Existing Forecast Endpoint

The current implementation uses:

```text
GET /timeseries/forecast-unit
```

This endpoint returns forecast data for a unit.

### Existing Retraining Endpoint

```text
POST /timeseries/retrain
```

This endpoint executes model retraining according to the current implementation.

### Existing Predictions Endpoint

```text
GET /predictions
```

This endpoint provides access to generated or persisted predictions when available.

Dedicated analytical ML endpoints may be created in a future version.

---

## 12. Screen Structure

In this version, the frontend focuses on displaying forecasted DEC/FEC values.

### Expected Components

- DEC/FEC forecast chart
- forecast preview area
- basic metric or model information when available

### Expected Behavior

- the user must be able to view forecasted DEC/FEC values
- the chart must present the prediction output clearly
- the screen does not need to act as a complete model performance dashboard
- TAM and SAM cards are not required to be part of model validation in this version

---

## 13. Acceptance Criteria

- The system must generate forecasts for DEC and/or FEC.
- The system must expose forecast results through the backend.
- The frontend must display the forecasted values.
- The system may calculate and return MAE as an initial metric.
- The system must support model retraining through the available endpoint.
- The system may persist generated predictions.
- The system must not require RMSE and MAPE in this version.
- The system must not require formal model status classification in this version.
- The system must not require full model documentation in this version.
- The system must not require model run versioning in this version.
- The system must not require a dedicated model performance screen in this version.
- The system must not require configurable training/forecast filters in this version.

---

## 14. Out of Scope for This Version

The following items are considered future evolutions and are not mandatory for the current delivery:

- RMSE metric
- MAPE metric
- combined metric catalog with RMSE, MAE and MAPE
- model status classification:
  - `within standard`
  - `warning`
  - `outside standard`
- full model documentation:
  - model name
  - dataset
  - training period
  - variables
  - version
  - training date
- `model_run_id`
- `model_version`
- persisted training metadata
- persisted metrics and parameters
- endpoint `/analytics/ml-model-performance`
- endpoint `/analytics/ml-forecast`
- endpoint `/analytics/ml-train`
- dedicated performance screen
- complete historical vs forecast comparison
- DEC/FEC/TAM/SAM cards integrated into model validation
- frontend filters for:
  - training period
  - forecast period
  - utility/region
  - target variable

---

## 15. Future Evolution

Future versions may include:

- RMSE, MAE and MAPE together
- formal model reliability status
- persisted model run metadata
- versioned model lifecycle
- dedicated ML performance endpoint
- dedicated ML forecast endpoint
- dedicated ML training endpoint
- historical vs predicted comparison chart
- configurable filters for training and forecast
- model documentation panel
- TAM/SAM cards as business context
- comparison between multiple models
- model explainability
- audit trail for training executions

---

## 16. Final Technical Notes

This version delivers an MVP forecasting capability for DEC and FEC indicators.

The delivered implementation should be evaluated as a first operational forecasting flow, not as a complete ML governance, validation and observability module.

The advanced items related to metric completeness, model status, training metadata, versioning, dedicated analytical endpoints and performance screens are classified as future evolutions, not mandatory scope for the current delivery.

---

## 22. Artifact References

| Artifact | Type | Description | Link | Status |
|---|---|---|---|---|
| ML Model Performance Screen | UI | Future screen to display forecasts, metrics and market context | N/A | Not yet designed |
| Market Context Cards | UI | DEC, FEC, TAM and SAM cards in the analytical view | N/A | In definition |
| Training and Evaluation Endpoint | API | Structure for training, forecasting and metrics | N/A | In definition |