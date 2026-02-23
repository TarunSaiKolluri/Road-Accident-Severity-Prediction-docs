# Overall System Architecture

The Road Accident Severity Prediction System is an end-to-end ML-Ops pipeline that integrates historical data analysis with real-time incident monitoring and alerting.

## High-Level Architecture

```mermaid
graph TB
    subgraph Data_Layer [Offline Research & Training]
        A1[US Accidents Dataset] --> A2[Preprocessing]
        A2 --> A3[Feature Engineering]
        A3 --> A4[Ensemble Training]
        A4 --> A5[(Model Artifacts)]
    end

    subgraph Live_Inference [Real-Time Production]
        B1((Live Traffic Feed)) --> B2[TomTom API Integration]
        B3((Weather Feed)) --> B2
        B2 --> B4[Prediction Pipeline]
        A5 --> B4
    end

    subgraph Service_Layer [Action & Visualization]
        B4 --> C1[Telegram Alert System]
        B4 --> C2[Interactive Streamlit Dashboard]
        A2 --> C2
    end

    C1 --> D1((Emergency Response))
    C2 --> D2((Traffic Analysts))
```

## Component Interconnectivity

### 1. Research Pipeline
The system begins with the 7.7M historical records, processed and engineered to train a robust XGBoost classifier. The output is a set of serialized artifacts (`.pkl`, `.npz`) that encapsulate the project's intelligence.

### 2. Monitoring Pipeline
The live flow consumes data from **TomTom** and **OpenWeatherMap**. This data is transformed to match the historical feature set and passed to the prediction model.

### 3. Action Layer
The prediction results are dual-cast:
- **Visualized**: On the Streamlit dashboard for long-term trend analysis.
- **Alerted**: Via Telegram for immediate operational awareness of fatal-risk incidents.

## Technical Stack
- **Languages**: Python 3.10+
- **ML Frameworks**: XGBoost, Scikit-Learn, LightGBM
- **Infrastucture**: Streamlit, Folium, Plotly
- **Protocols**: REST API (TomTom, OpenWeatherMap, Telegram)
