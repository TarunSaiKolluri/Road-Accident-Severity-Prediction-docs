# Real-Time API Architecture

This module facilitates the ingestion of live traffic and meteorological data, bridging the gap between static historical models and real-world conditions.

## Architecture Diagram

```mermaid
graph TB
    A[Scheduler / User Trigger] --> B[tomtom_api.py]
    
    subgraph Data_Inflow [External Ingestion]
        B --> C1[TomTom Traffic API]
        B --> C2[OpenWeatherMap API]
    end
    
    C1 --> D1[Fetch Incident Bounding Box]
    C2 --> D2[Fetch Current Weather by Lat/Lon]
    
    subgraph Processing_Layer [Enrichment & Transformation]
        D1 & D2 --> E[Incident Enrichment]
        E --> F[Weather Data Caching]
        F --> G[Categorical Encoding]
        G --> H[Infrastructure Defaulting]
    end
    
    H --> I[Live Feature Vector]
    I --> J[Prediction Pipeline]
```

## External Services

### 1. TomTom Incident Details API
- **Input**: Bounding Box (BBOX) coordinates defined in `config.yaml`.
- **Output**: JSON payload containing location, magnitude of delay, and geometry.

### 2. OpenWeatherMap API
- **Input**: Lat/Lon coordinates from TomTom incidents.
- **Output**: Real-time metrics: Temperature, Humidity, Pressure, Visibility, and Wind Speed.

## Local Optimizations
- **Weather Caching**: Stores weather results for 10 minutes to reduce API latency and minimize cost.
- **Feature Alignment**: Dynamically maps live weather descriptions (e.g., "Scattered Clouds") to the model's learned labels.
- **Fallback Logic**: Provides safe default values if an external API is unreachable.
