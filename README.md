# Smart Agriculture Pipeline

## Project Overview
Smart Agriculture Pipeline is a data engineering and analytics project designed to predict rice crop productivity by integrating agricultural statistics from BPS and historical weather data from BMKG.

The project combines ETL processes, feature engineering, predictive modeling, and interactive data visualization to support data-driven agricultural analysis.

## Key Features
- ETL (Extract, Transform, Load) pipeline
- Data cleaning and standardization
- Missing value handling
- Data aggregation and integration
- Feature engineering
- Crop productivity prediction
- Model performance evaluation
- Interactive analytical dashboard

## Technologies Used
| Technology | Purpose |
|---|---|
| Python | Data processing and automation |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computation |
| PostgreSQL | Relational database |
| SQLAlchemy | Database integration |
| Scikit-learn | Predictive modeling |
| Matplotlib | Data visualization |
| Streamlit | Interactive dashboard |
| Plotly | Interactive charts |
| Joblib | Model serialization |

## Data Sources
- BPS: Rice production, harvested area, and productivity data
- BMKG: Historical temperature, rainfall, humidity, and other weather variables
- Data period: 2024

## Data Pipeline
```mermaid
flowchart TD
    A[BPS Agricultural Data] --> C[Data Extraction]
    B[BMKG Weather Data] --> C
    C --> D[Data Cleaning]
    D --> E[Feature Engineering]
    E --> F[Data Integration]
    F --> G[PostgreSQL Database]
    G --> H[Multiple Linear Regression]
    H --> I[Model Evaluation]
    I --> J[Streamlit Dashboard]
```

## Predictive Model
Multiple Linear Regression is used to estimate crop productivity based on agricultural and weather variables.

Model evaluation metrics include:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Documentation
- [View Project Report](SMART%20AGRICULTURE%20PIPELINE.pdf)
- [Original Team Repository](https://github.com/BangNopall/smart-agriculture-pipeline)
- [Interactive Dashboard](http://54.179.70.136/)

## Sustainable Development Goals
SDG 2 - Zero Hunger
