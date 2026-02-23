# Dashboard Architecture

The frontend is built using Streamlit, providing a collaborative environment for researchers and traffic controllers to visualize historical patterns and live risks.

## Architecture Diagram

```mermaid
graph TB
    A[User Browser] --> B[Streamlit Server]
    
    subgraph Sidebar [Control Panel]
        B --> C1[Filter by Severity]
        B --> C2[Filter by State/City]
        B --> C3[Trigger Live Sync]
    end
    
    subgraph Visualization [Data Panels]
        B --> D1[Folium Interactive Map]
        B --> D2[Plotly Trend Charts]
        B --> D3[Statistical Heatmaps]
    end
    
    subgraph Logic [Backend Integration]
        B --> E1[Load processed_data.csv]
        B --> E2[Invoke TomTom API]
        B --> E3[Trigger Prediction Loop]
    end
    
    E1 & E2 & E3 --> D1 & D2 & D3
```

## Key Visualizations

### 1. Interactive Folium Map
- Displays accident clusters using HeatMap and MarkerCluster plugins.
- Color-coded markers denote severity (Red: Fatal, Orange: Serious, Green: Minor).

### 2. Statistical Analytics
- **Hourly Heatmap**: Visualizes high-frequency accident windows across days of the week.
- **Weather Analysis**: Box plots showing the correlation between visibility and accident severity.
- **State Rankings**: Comparative charts of accident frequency across the US.

### 3. Real-Time Monitor
- A dedicated tab that fetches live data and runs it through the prediction pipeline, updating the view dynamically.
