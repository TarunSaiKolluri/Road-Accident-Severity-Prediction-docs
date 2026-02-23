# Data Preprocessing Architecture

The Data Preprocessing module is responsible for cleaning, transforming, and preparing the raw US Accident dataset (7.7M records) for model training and inference.

## Architecture Diagram

```mermaid
graph TB
    A[Raw US Accidents CSV] --> B[Data Loading Component]
    B --> C{Sample Mode Enabled?}
    C -- Yes --> D[Randomly Sample 2M Rows]
    C -- No --> E[Load Full Dataset]
    D --> F[Severity Mapping]
    E --> F
    F --> G[Categorize into 3 Classes: Minor, Serious, Fatal]
    G --> H[Temporal Feature Extraction]
    H --> I[Extract: Hour, DayOfWeek, Month, Year]
    I --> J[Null Value Imputation]
    J --> K[Numeric: Median Imputation]
    K --> L[Categorical: Constant/Unknown Mode]
    L --> M[Label Encoding & Scaling]
    M --> N[Save Processed Artifacts]
    N --> O[data/processed/train_test_data.npz]
    N --> P[models/scaler.pkl]
    N --> Q[models/label_encoders.pkl]
```

## Key Components

### 1. Data Loader
- Handles high-memory CSV reading using `low_memory=False` and selective column loading.
- Includes a toggle for `SAMPLE_MODE` to allow development on a subset of the 7.7M rows.

### 2. Severity Mapper
- Simplifies the original 4-level severity into a 3-class system optimized for predictive accuracy.
- Maps original values 3 and 4 to a single "Fatal" category.

### 3. Feature Processor
- **Imputation**: Uses median for numeric columns and "Unknown" for categorical columns.
- **Categorical Handling**: Uses `LabelEncoder` for high-cardinality features like `Weather_Condition`.
- **Scaling**: Applies `StandardScaler` to normalize feature distributions.

## Outputs
- **Scaled Features**: Ready for ensemble training.
- **Preprocessors**: Saved as pickles to ensure consistency during live inference.
