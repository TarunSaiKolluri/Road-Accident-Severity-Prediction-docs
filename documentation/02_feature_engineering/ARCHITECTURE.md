# Feature Engineering Architecture

This module enriches the processed dataset with domain-specific features related to time, geography, and infrastructure risk to improve the model's predictive power.

## Architecture Diagram

```mermaid
graph TB
    A[Processed Data] --> B[Feature Engineering Pipeline]
    
    subgraph Temporal_Features [Temporal Enrichment]
        B --> C1[extract_temporal_features]
        C1 --> D1[Rush_Hour Indicator]
        C1 --> E1[Weekend Flag]
        C1 --> F1[Night_Driving Flag]
    end
    
    subgraph Spatial_Features [Spatial Context]
        B --> C2[create_location_features]
        C2 --> D2[Distance_From_US_Center]
        C2 --> E2[Coastal_Zone Indicator]
    end
    
    subgraph Risk_Assessment [Risk Scoring]
        B --> C3[create_weather_risk]
        B --> C4[create_infrastructure_risk]
        C3 --> D3[Weather_Risk_Level: 0-2]
        C4 --> E3[Infrastructure_Risk_Score: Sum of Binary Flags]
    end
    
    D1 & E1 & F1 & D2 & E2 & D3 & E3 --> G[Engineer Data Output]
```

## Advanced Features Detail

### Temporal Features
- **Rush Hour**: Flags accidents occurring during peak traffic windows (7-9 AM, 4-7 PM).
- **Night Driving**: Heuristic identifying higher-risk visibility periods (8 PM - 5 AM).

### Spatial Features
- **Distance from US Center**: Uses Euclidean distance from geographic center (39.8283, -98.5795) to capture regional density effects.
- **Coastal Zone**: Rough heuristic based on longitude to identify humidity/weather patterns associated with coastal regions.

### Risk Metrics
- **Weather Risk Level**: Groups 100+ weather conditions into Low (0), Medium (1), and High (2) risk categories.
- **Infrastructure Risk Score**: A composite score calculated by summing presence indicators of road features like Junctions, Crossings, Traffic Signals, and Railway crossings.

## Implementation Notes
- Designed for stateless execution; can be applied to both batch training data and live API incidents.
- Uses `numpy` vectorization for high performance on large datasets.
