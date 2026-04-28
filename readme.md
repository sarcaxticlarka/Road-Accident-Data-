# Road Accident Severity Analysis Dashboard Report

## Project Overview

This Tableau project analyzes large-scale road accident data to uncover patterns behind severe crashes. The goal was to understand **when accidents become severe, what environmental conditions increase risk, and which road infrastructure elements contribute most to dangerous accidents.**

The dashboard was divided into **3 major analytical dashboards**, each focused on answering a specific business question.

---

# Dashboard 1: Executive Risk Overview Dashboard
![alt text](image.png)
## Objective

This dashboard provides a high-level summary of the most important accident severity indicators so decision-makers can quickly identify major risk factors without exploring detailed charts.

---

## 1. Peak Risk Hour KPI

### Why this KPI was used

A KPI card instantly highlights the single most dangerous hour of the day.
Instead of making users scan a full hourly chart, this KPI directly answers:

**"At what hour do accidents become most severe?"**

### Business Value

Traffic authorities can deploy emergency teams during this hour.

### Insight

* Late-night hours showed highest severity
* Lower traffic volume but more fatal crashes
* Possible causes: fatigue, drunk driving, poor visibility

---

## 2. Worst Season KPI

### Why this KPI was used

A KPI quickly identifies which season has the highest accident severity.

### Business Question Answered

**"Which season creates maximum accident risk?"**

### Insight

* Winter showed highest severity
* Snow, fog, icy roads increase crash severity

---

## 3. Weekend vs Weekday Delta KPI

### Why this KPI was used

This KPI compares severity differences between weekends and weekdays.

### Why KPI instead of chart?

A single delta number makes comparison easier.

### Insight

* Weekend accidents were more severe
* Night travel and recreational trips likely contribute

---

## 4. Night Severe Share KPI

### Why this KPI was used

Shows percentage of severe accidents happening at night.

### Business Question

**"How dangerous is night driving?"**

### Insight

* Large share of severe accidents occur during night hours
* Visibility issues increase accident severity

---

## 5. Riskiest Weather KPI

### Why this KPI was used

Instantly identifies the most dangerous weather condition.

### Insight

* Snow/Fog/Heavy rain created highest accident severity

---

## Executive Dashboard Outcome

This dashboard helps executives quickly understand major accident risk indicators.

---

# Dashboard 2: Temporal & Environmental Analysis Dashboard
![alt text](image-1.png)
## Objective

This dashboard explores how accident severity changes across time and weather conditions.

---

## 1. Hourly Severity Trend Chart

### Why Bar Chart?

Bar charts are ideal for comparing values across discrete hourly buckets.

### Business Question

**"Which hours show highest accident severity?"**

### Insights

* Midnight and late-night hours show highest severity
* Morning commute hours show lower severity

---

## 2. Day vs Time Heatmap

### Why Heatmap?

Heatmaps are best when comparing two categorical dimensions.

It helps analyze:

* Day of week
* Time of day

simultaneously.

### Business Question

**"Which day-time combinations are most dangerous?"**

### Insights

* Weekend nights showed highest severity
* Morning periods were relatively safer

---

## 3. Temperature vs Severity by Season (Line Chart)

### Why Line Chart?

Line charts show continuous relationships between temperature bins and severity.

### Business Question

**"How does temperature affect accident severity across seasons?"**

### Insights

* Extreme cold temperatures increase severity
* Seasonal behavior differs significantly

---

## 4. Weather Condition Severity Analysis

### Why Ranking Chart/KPI?

Helps identify the most dangerous weather conditions.

### Insights

* Snow
* Fog
* Heavy rain

These weather conditions increase accident severity.

---

## 5. Visibility Analysis

### Why this chart?

Shows how poor visibility impacts accidents.

### Insights

* Lower visibility correlates with more severe crashes

---

## Dashboard Outcome

This dashboard helps transportation teams predict high-risk periods and weather conditions.

---

# Dashboard 3: Road Infrastructure & Operational Impact Dashboard
![alt text](image-2.png)
## Objective

This dashboard identifies infrastructure elements that increase accident severity and operational disruption.

---

## 1. Feature Lift Analysis (Bar Chart)

### Why Bar Chart?

Bar charts make feature comparison easy.

Features analyzed:

* Junction
* Traffic Signal
* Crossing
* Stop
* Railway
* Roundabout
* Give Way

### Business Question

**"Which road features are most associated with severe accidents?"**

### Insights

* Junctions showed highest severity lift
* Crossings were highly risky
* Signals also contributed significantly

---

## 2. Severe Distance Analysis

### Why this chart?

Shows how far severe accidents impact road traffic.

### Insights

* Severe crashes affect larger road areas

---

## 3. Duration Analysis

### Why this chart?

Shows how long severe accidents disrupt roads.

### Insights

* Severe crashes create longer traffic delays
* Emergency response time becomes critical

---

## 4. Geographic Hotspot Map

### Why Map Visualization?

Maps help identify geographic accident clusters.

### Business Question

**"Where do severe accidents happen most frequently?"**

### Insights

* Urban areas showed high accident concentration
* Certain states had repeated hotspots

---

## Dashboard Outcome

This dashboard helps urban planners improve road infrastructure and reduce traffic disruption.

---

# Final Business Impact

This project helps:

* Traffic departments improve safety planning
* Emergency teams optimize deployment
* Urban planners redesign risky roads
* Insurance firms understand accident risk

---

# Final Key Insights

* Night driving is highly dangerous
* Winter increases accident severity
* Weekend crashes are more severe
* Junctions are major accident hotspots
* Poor weather strongly increases accident risk

---

# Tools Used

* Tableau
* Data Cleaning
* Feature Engineering
* Data Analysis
* Data Visualization

---

# Conclusion

This project transforms raw accident records into actionable insights that can help reduce severe accidents and improve public road safety.

Tableau Public : https://public.tableau.com/app/profile/md.sajjan8380/viz/RoadAccidentDataofUSA/Dashboard1?publish=yes