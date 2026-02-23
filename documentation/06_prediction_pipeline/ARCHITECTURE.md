# Prediction Pipeline Architecture

The Prediction Pipeline is the central orchestrator that coordinates between preprocessors, the trained model, and live input data to generate severity assessments.

## Architecture Diagram

```mermaid
graph TB
    A[Live Incident / Manual Input] --> B[Prediction Orchestrator]
    
    subgraph Preparation [Data Preparation]
        B --> C1[Load Label Encoders]
        B --> C2[Load Scaler]
        B --> C3[Feature Alignment]
    end
    
    subgraph Inference [Model Inference]
        C1 & C2 & C3 --> D[Scaled Feature Vector]
        D --> E[Load XGBoost Model]
        E --> F[predict_proba Execution]
    end
    
    subgraph Post_Processing [Result Interpretation]
        F --> G[Calculate Max Probability]
        G --> H[Map Class Index to Label]
        H --> I[Consolidated Result Object]
    end
    
    I --> J[Dashboard / Alert System]
```

## Process Flow

### 1. Feature Alignment
- Ensures that the input data contains all features used during training.
- Reorders columns to match the model's expected `feature_names` array.
- Handles default values for features not provided in live feeds (e.g., specific infrastructure flags).

### 2. Transformation
- Applies the saved `StandardScaler` to the feature vector.
- Encodes string labels using the fitted `LabelEncoders`.

### 3. Execution
- Uses XGBoost's `predict_proba()` to get the raw probability distribution.
- Encapsulates the result in a standard Python dictionary for easy consumption by downstream systems.
