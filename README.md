# oil-well-production-analysis
## Objective
Explore and understand the oil well production dataset in order to identify patterns,
data quality issues, and potential variables useful for predictive modeling.

## Dataset
Source: [Kaggle Oil Well Production Dataset](https://www.kaggle.com/datasets/ruslanzalevskikh/oil-well)

## Data Understanding

The dataset contains operational parameters from an oil well between 2013 and 2021, including oil production, liquid production, gas production, water cut, reservoir pressure, and other operational measurements.

Initial exploration was conducted to understand the structure of the dataset, the available variables, and potential data quality issues.

## Data Preprocessing

Raw operational data from the oil well was cleaned and standardized before analysis. Column names were normalized, dates were converted to datetime format, and the cleaned dataset was stored in the data/processed directory.

## Data Cleaning
### Handling missing dates
The time series contained a single missing daily observation (2015-05-31).
To ensure a consistent daily frequency, the dataset was reindexed using a daily time index and the missing observation was filled using linear interpolation.

Because only one value was missing in a dataset spanning several years, this approach preserves temporal continuity while introducing negligible distortion to the data.

### Outlier inspection
Boxplot analysis was performed to inspect the distribution of key variables.

Although some extreme values are present, they appear consistent with normal operational variability of the well rather than measurement errors. Therefore, no observations were removed at this stage.

![Outliers](outputs/figures/boxplots.png)

### Data Cleaning Summary
Overall, the dataset required minimal cleaning. The main issue identified was a single missing date in the time series, which was handled by enforcing a daily frequency and filling the missing observation via linear interpolation.

Additional validation checks confirmed:
- No missing values across variables
- No duplicate timestamps
- Physical consistency between oil, water, and total liquid production

## Exploratory Data Analysis (EDA)

### Dataset Overview

The cleaned dataset contains **2,940 daily observations** of oil well operational data spanning from **January 2013 to January 2021**. The dataset includes the following variables:

- Oil production volume
- Total liquid production
- Gas production
- Water production
- Water cut (percentage of water in produced fluids)
- Working hours
- Dynamic fluid level
- Reservoir pressure

Initial descriptive statistics show that the well produces an average of **17.6 m³/day of oil**, with values ranging from **0 to 49 m³/day**. The average water cut is approximately **70%**, indicating that a significant fraction of produced fluids consists of water, which is common in mature oil wells.

---

### Temporal Behavior of Production

Time series visualization reveals a **clear decline in oil production over the analyzed period**. Production starts at relatively high levels in 2013 and gradually decreases toward 2021. This pattern is typical in oil reservoirs as the available hydrocarbons are progressively depleted.

![Oil production](outputs/figures/30days_average_oil_production.png)

At the same time, **water cut increases over time**, suggesting an increasing proportion of water in the produced fluids. This behavior is consistent with the phenomenon known as **water breakthrough**, where water from surrounding formations begins to dominate production as reservoir pressure declines.

![Water cut](outputs/figures/water_cut.png)

Reservoir pressure also shows a **gradual downward trend**, which is characteristic of **reservoir depletion** as fluids are extracted from the formation.

![Reservoir pressure](outputs/figures/reservoir_pressure.png)

---

### Fluid Production Dynamics

Analysis of fluid production shows that total liquid production is composed of both oil and water. Over time, the relative contribution of water increases while oil production declines.

This shift indicates that the well is transitioning toward a more **water-dominated production regime**, a typical stage in the lifecycle of mature oil fields.

![Fluid production](outputs/figures/fluid_production.png)

---

### Correlation Analysis

A correlation analysis was performed to explore relationships between key operational variables.

![Correlation matrix](outputs/figures/correlation_matrix.png)

The results reveal several meaningful relationships:

- **Oil production is negatively correlated with water cut**, indicating that higher water fractions are associated with lower oil output.

![Oil production vs water cut](outputs/figures/oil_production_vs_water_cut.png)

- **Oil production shows a positive relationship with reservoir pressure**, suggesting that higher reservoir pressure supports higher production rates.

![Oil production vs reservoir pressure](outputs/figures/oil_production_vs_reservoir_pressure.png)

- **Liquid production is strongly correlated with water production**, reflecting the increasing contribution of water to total produced fluids.

![Liquid production vs water production](outputs/figures/liquid_production_vs_water_production.png)

These relationships are physically consistent with expected reservoir behavior and provide useful insights for subsequent modeling and forecasting.

---

### Key Insights from EDA

The exploratory analysis highlights several important characteristics of the well:

- Oil production exhibits a **clear declining trend over time**.
- **Water cut increases steadily**, indicating growing water production.
- **Reservoir pressure decreases gradually**, suggesting reservoir depletion.
- Production dynamics reflect the behavior of a **mature oil well approaching late-stage production**.

---

## Decline Curve Analysis

To estimate the long-term behavior of the well, **Decline Curve Analysis (DCA)** was applied. This technique is widely used in petroleum engineering to model production decline and forecast future output.

The analysis was implemented in the notebook:

```
notebooks/04_decline_curve_analysis.ipynb
```
---
### Decline Models

Two decline models were evaluated to describe the production behavior of the well:

#### Exponential Decline

$$
q(t) = q_i e^{-Dt}
$$

Where:

- $q(t)$ is the production rate at time $t$
- $q_i$ is the initial production rate
- $D$ is the decline rate

This model assumes a **constant decline rate over time**.

---

#### Hyperbolic Decline (Arps Model)

$$
q(t) = \frac{q_i}{(1 + bDt)^{1/b}}
$$

Where:

- $b$ controls the curvature of the decline
- the decline rate decreases over time

This model is more flexible and typically provides a **better fit for real wells**.

---

### Model Fitting

Both models were fitted using **nonlinear least squares optimization** with `scipy.optimize.curve_fit`.

To evaluate model performance, two metrics were used:

- **Root Mean Squared Error (RMSE)** → measures prediction error
- **R² Score** → measures goodness of fit

The model with the lowest RMSE is automatically selected as the **best decline model**.

---

### Production Forecast

Once the best decline model is selected, it is used to forecast **future oil production** over a specified time horizon.

This allows:

- estimating production trends
- understanding long-term well behavior
- supporting decision-making

---

### Estimated Ultimate Recovery (EUR)

Using the forecast, the **Estimated Ultimate Recovery (EUR)** is calculated:

```python
EUR = cumulative_production + forecasted_production
```
---

### Economic Limit Analysis

In real-world operations, wells are not produced indefinitely. Production stops when it becomes economically unviable.

An economic threshold was defined:

```python
economic_limit = 5  # m3/day
```
Using the forecasted production, the first time where production falls below this threshold is identified.

This allows estimation of:
- the economic limit date
- the abandonment point of the well

If the production does not fall below the threshold within the forecast horizon, the well is considered economically viable for that period.

---

### Revenue Estimation

To translate production into business value, a simplified revenue model was implemented:

```python
OIL_PRICE = 70  # USD per m3
revenue = q_forecast * OIL_PRICE
total_revenue = revenue.sum()
```
This represents the total projected revenue over the forecast period.

---

### Revenue Until Economic Limit

A more realistic scenario considers only production until the economic limit is reached:
```python
if idx_limit is not None:
    q_economic = q_forecast[:idx_limit]
else:
    q_economic = q_forecast

total_revenue_economic = (q_economic * OIL_PRICE).sum()
```
This allows:

- estimating realistic revenue
- identifying when production should stop
- linking technical modeling with economic decision-making

---

### Economic Interpretation

By combining decline models, forecasting, and economic thresholds:

- production behavior is modeled mathematically
- future output is estimated
- operational decisions can be simulated

This workflow reflects how Decline Curve Analysis (DCA) is applied in real oil & gas engineering and data analytics.

---

### Key Visualizations

The analysis includes several visualizations to interpret well performance:

#### Oil Production Over Time

Shows the historical production trend of the well.

![Oil production](outputs/figures/30days_average_oil_production.png)

---

#### Decline Curve Model Fit

Comparison between historical production and the fitted decline model.

![Decline curve analysis](outputs/figures/decline_model_comparison.png)
---

#### Model Comparison

Visual comparison between the exponential and hyperbolic decline models.

![Model comparison](outputs/figures/decline_model_comparison.png)

---

#### Production Forecast

Projection of future oil production based on the selected decline model.

![Production forecast](outputs/figures/forecast.png)

---

#### Cumulative Production and EUR Projection

Shows the cumulative production and the projected ultimate recovery of the well.

![Eur projection](outputs/figures/eur_projection.png)

---

## Interactive Dashboard

An interactive dashboard was developed using **Streamlit** to explore production forecasts dynamically.

The dashboard allows users to:

- choose the decline model (Exponential or Hyperbolic)
- adjust the forecast horizon
- visualize historical production
- explore future production scenarios
- estimate the **Estimated Ultimate Recovery (EUR)** interactively

### Running the Dashboard

From the root directory of the project:

```bash
streamlit run app/dashboard.py
```

The application will open automatically in the browser.

---

## Field-Level Production Analysis

To extend the analysis beyond a single well, a **multi-well scenario** was simulated in order to evaluate field-level performance and compare production behavior across wells.

---

### Multi-Well Simulation

Since only one well dataset was available, additional wells were generated by introducing controlled variability:

- random noise to simulate measurement variability  
- scaling factors to represent different production capacities  
- decline variations to simulate reservoir heterogeneity  

This approach allows modeling a more realistic oil field with multiple wells operating under slightly different conditions.

---

### Well-Level Summary

A summary table was created aggregating key production metrics per well:

- average oil production  
- maximum production rate  
- cumulative production  
- average water cut  
- average reservoir pressure  

This provides a quick overview of well performance and reservoir conditions.

---

### Decline Curve Analysis per Well

Each well was independently analyzed using **Decline Curve Analysis (DCA)**:

- Exponential and Hyperbolic models were fitted  
- The best model was selected based on RMSE  
- Production forecasts were generated for each well  

This allows understanding how each well behaves over time and estimating future production.

---

### Estimated Ultimate Recovery (EUR)

The **EUR** was calculated for each well as:

```python
EUR = cumulative historical production + forecasted production
```
Wells were then ranked based on EUR to identify top and low performers.

---

### Well Classification (Tiering)

Wells were classified into performance tiers using quantiles:

- **Top** → highest EUR wells  
- **Mid** → mid performers  
- **Low** → lowest EUR wells  

This segmentation is useful for prioritization and decision-making.

---

### Production Comparison Across Wells

Production trends were visualized for all wells:

- time series plots with smoothed production  
- direct comparison of decline behavior  
- identification of variability between wells  

This helps highlight differences in reservoir performance and decline dynamics.

---

### Forecast per Well

A combined visualization was created showing:

- historical production  
- forecasted production  
- transition point between real data and model  

This enables a clear comparison of both current performance and expected future behavior.

---

### Economic Limit Analysis

To incorporate real-world constraints, an **economic limit** was defined:

```python
economic_limit = 5 m3/day
```
For each well:

- the point where production falls below the threshold was identified  
- the corresponding **abandonment date** was estimated  

This connects technical modeling with operational decision-making.

---

### Integrated Visualization

A final combined plot includes:

- historical production (solid lines)  
- forecasted production (dashed lines)  
- transition points (last observed data)  
- economic limit threshold  
- abandonment points per well  

This provides a comprehensive view of well performance, future production, and economic viability.

---

### Key Insights

- Wells show different decline behaviors due to simulated variability  
- Hyperbolic decline was generally selected as the best model  
- High-EUR wells maintain production above the economic limit longer  
- Lower-performing wells reach abandonment earlier  
- Forecasting combined with economic thresholds enables better operational decisions  

---

### Business Impact

This analysis demonstrates how data-driven modeling can support:

- production forecasting  
- asset ranking and prioritization  
- economic decision-making  
- field development strategy  

---

### Visualizations

#### EUR by Well
![EUR by Well](outputs/figures/eur_wells.png)

---

#### Production per Well
![Production per Well](outputs/figures/production_by_well.png)

---

#### Forecast with Economic Limit
![Forecast with Economic Limit](outputs/figures/forecast_with_economic_limit.png)

---

## Project Summary

This project presents an end-to-end analysis of oil well production using **Decline Curve Analysis (DCA)**, extended from a single-well scenario to a multi-well field simulation.

The workflow integrates data processing, mathematical modeling, forecasting, and economic evaluation to replicate a realistic oil & gas analytics use case.

---

### Key Components

- **Data Processing**  
  Cleaning and preparation of time series production data.

- **Decline Curve Modeling**  
  Implementation of Exponential and Hyperbolic decline models, with automatic model selection based on RMSE.

- **Production Forecasting**  
  Estimation of future production profiles using the best-fit model.

- **Estimated Ultimate Recovery (EUR)**  
  Calculation of total recoverable oil per well.

- **Multi-Well Simulation**  
  Generation of a synthetic field with multiple wells to enable comparative analysis.

- **Well Ranking & Classification**  
  Wells ranked by EUR and categorized into performance tiers.

- **Economic Limit Analysis**  
  Identification of abandonment timing based on a defined production threshold.

- **Revenue Estimation**  
  Translation of production forecasts into economic value.

- **Data Visualization**  
  Clear visual storytelling combining historical data, forecasts, and economic insights.

---

### Key Outcomes

- Developed a scalable workflow for **production analysis and forecasting**  
- Demonstrated how **decline models support operational decisions**  
- Integrated **technical modeling with economic evaluation**  
- Enabled comparison across wells to identify **top-performing assets**  

---

### Tools & Technologies

- **Python** (NumPy, Pandas, SciPy)
- **Machine Learning / Optimization** (`curve_fit`)
- **Data Visualization** (Matplotlib, Seaborn)
- **Time Series Analysis**
- **Streamlit** (interactive dashboard)

---

### Real-World Relevance

This project reflects common workflows in the **oil & gas industry**, where decline curve analysis is used to:

- forecast production  
- estimate reserves  
- evaluate well performance  
- support investment and operational decisions  

---

### Final Note

The project demonstrates the ability to bridge **data analysis, mathematical modeling, and business interpretation**, delivering insights that are both technically sound and operationally relevant.

[Steamlit](https://oil-well-appuction-analysis-dashboard.streamlit.app/)