# US Ozone Air Quality Dashboard (2020)

An interactive Power BI dashboard exploring how ozone air quality changed across the United States in 2020, by month, by state, and by health category.

![US ozone air quality dashboard](dashboard.png)

## Key findings

- **Seasonal pattern:** the average Air Quality Index (AQI) peaked in August (44.38) and was lowest in December (28.05).
- **Highest state:** Arizona had the highest average AQI (49.27), followed by Colorado (45.43) and California (45.15).
- **Mostly good air:** 90.55% of readings were in the "Good" category and 8.11% were "Moderate".
- **Ozone and AQI:** higher ozone concentration goes with higher AQI (correlation of about 0.79). This is expected, because AQI is calculated from ozone levels.

## Dataset

Daily ozone measurements from outdoor monitoring stations across the US in 2020, including date, location, ozone concentration, and AQI.

- 390,796 readings analyzed, covering the 50 states and Washington, DC
- 1,127 readings from Mexico and Puerto Rico were filtered out, so all results describe US states and DC

## Questions and visuals

| Question | Visual |
|---|---|
| How does the average AQI change throughout 2020? | Line chart |
| Which 10 states have the highest average AQI? | Bar chart |
| How are readings distributed across AQI categories? | Donut chart |
| How does ozone concentration relate to AQI? | Scatter plot |
| How does the average AQI vary by location? | Filled map |

The dashboard also has summary cards and a state filter that updates every visual.

## Files

| File | Contents |
|---|---|
| `us_ozone_dashboard.pbix` | Interactive dashboard (open with Power BI Desktop) |
| `US_Ozone_Presentation.pdf` | Presentation of the questions and findings |
| `dashboard.png` | Screenshot of the dashboard |

## About

Team project by three Data Science students at the University of Jeddah for the Data Visualization course (CCDS 311).
