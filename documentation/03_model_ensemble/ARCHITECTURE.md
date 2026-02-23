# Model Ensemble Architecture

The modeling layer uses an ensemble of gradient-boosted trees and random forests to achieve high precision and recall across all severity classes.

## Architecture Diagram

```mermaid
graph TB
    A[Engineered Training Data] --> B[Ensemble Training Layer]
    
    subgraph Base_Learners [Base Models]
        B --> C1[Random Forest]
        B --> C2[XGBoost]
        B --> C3[LightGBM]
    end
    
    C1 --> D1[Balanced Class Weights]
    C2 --> D2[Histogram-based Tree Method]
    C3 --> D3[Leaves-wise Growth]
    
    D1 & D2 & D3 --> E[Evaluation Component]
    E --> F{Select Best Model}
    
    F --> G[XGBoost - Primary Estimator]
    G --> H[models/us_accident_severity_model.pkl]
```

## Model Comparison

| Model | characteristics | Role |
|-------|-----------------|------|
| **Random Forest** | Robust to noise, handles outliers well. | Baseline comparison. |
| **XGBoost** | High performance, GPU support, advanced regularization. | **Primary Predictor** (87.27% Acc). |
| **LightGBM** | Fastest training, low memory usage for large datasets. | Validation learner. |

## XGBoost Configuration
- **Objective**: `multi:softprob` to provide detailed probability distributions.
- **Tree Method**: `hist` for optimized training on 7.7M rows.
- **Regularization**: Tuned max depth (8) and learning rate (0.1) to prevent overfitting.

## Inference Strategy
The system selects the best performing model (XGBoost) for deployment. Live inference uses the saved pickle file to ensure the same mathematical weights are applied as during the research phase.
