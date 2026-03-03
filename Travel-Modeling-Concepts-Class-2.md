# Travel Modeling Class 2
**February 18, 2026**

---

## Overall Context

This session continues the discussion of regional travel modeling, focusing on:

- How PSRC (Puget Sound Regional Council) uses models for the Regional Transportation Plan (RTP)
- The relationship between:
  - **Soundcast** (activity-based travel demand model)
  - **UrbanSim** (land use model)
  - A macroeconomic model (e.g., REMI)
- Activity-based model (ABM) frameworks
- Emissions, equity analysis, and policy applications

---

# 1. Purpose of the Modeling Framework

The models primarily support the **Regional Transportation Plan (RTP)** and **Land Use Vision** at PSRC.

They are used to:

- Compare transportation investment scenarios
- Evaluate funding levels and project timing
- Estimate:
  - Vehicle miles traveled (VMT)
  - Mode share (drive, transit, walk, bike)
  - Greenhouse gas emissions and air pollutants
  - Accessibility and equity outcomes

Rather than running unlimited scenarios, the region typically evaluates a limited number of investment alternatives to keep analysis manageable.

---

# 2. Four-Step Model vs. Activity-Based Model

## Traditional Four-Step Model

1. Trip generation  
2. Trip distribution  
3. Mode choice  
4. Route assignment  

**Focus:** Trips between zones (TAZs)

---

## Activity-Based Model (Soundcast)

Instead of modeling trips abstractly, it models:

- Individual people
- Their daily activity patterns
- Their decisions throughout the day

---

## Key Differences

| Four-Step Model | Activity-Based Model |
|-----------------|----------------------|
| Trips | Activities & tours |
| Zone-level | Parcel + person-level |
| Aggregate | Individual simulation |
| Static trip generation | Day pattern choice |

The ABM simulates:

- Who travels
- Why they travel
- Where they go
- When they travel
- What mode they choose
- Which route they take

It is heavily based on **travel survey data**, especially detailed **travel diary data**.

---

# 3. How Activity-Based Models Work

## Core Concept: Utility Maximization

Each simulated person:

- Maximizes **utility** (benefit)

Subject to:

- Time constraints
- Cost constraints
- Household interactions
- Accessibility

Models are:

- Probabilistic (stochastic)
- Based on discrete choice models
- Calibrated using travel survey data

Each modeled decision (destination, mode, trip rates, etc.) depends on factors such as:

- Income
- Household size
- Car ownership
- Presence of children
- Job type
- Accessibility (primarily travel time and cost)

### Examples

- Young children in household → higher probability of shared rides (S2, S3)
- No car → strong negative coefficient for drive-alone
- Lower income → higher probability of transit use

---

# 4. Synthetic Population

The model relies on a **synthetic population** to simulate travel choices.

Each row represents a person and includes attributes such as:

- Age
- Income
- Race (base year)
- Employment
- Household structure

Each simulated traveler chooses:

- Daily activities
- Destinations
- Modes
- Schedules

Workers are assigned specific job locations.

---

# 5. Integration with UrbanSim (Land Use Model)

Soundcast depends on data from **UrbanSim** (land use model).

UrbanSim, in turn, uses macroeconomic forecast data (e.g., **REMI**).

At the same time:

UrbanSim depends on **Soundcast travel skims** (travel time and cost between locations).

This creates a **two-way interaction** between land use and transportation.

---

## Accessibility Influences

Travel accessibility affects:

- Where people live
- Where jobs locate
- Development patterns

### Example

A new highway increases accessibility to an area →  
Development becomes more attractive →  
More people move there →  
Traffic increases →  
Travel times increase →  
Accessibility changes again.

---

## Integrated Runs

For long-range forecasts (to 2050):

Models run in **iterative cycles**:

1. Travel model produces outputs
2. Outputs feed into UrbanSim
3. UrbanSim updates land use
4. Land use feeds back into travel model

These integrated runs are **computationally intensive** and may run for **up to a full week**.

---

# 6. Economic Inputs (REMI)

Macro forecasts provide:

- Population (by age, race, gender)
- Jobs (by sector)
- County-level totals

Counties provide:

- Growth targets
- Jobs
- Housing units

UrbanSim uses this information to:

- Allocate households spatially
- Allocate jobs spatially
- Produce land use forecasts

### Potential Future Improvement

Using **REMI racial forecasts** to support improved equity forecasting.

---

# 7. Emissions Modeling

Emissions are derived from:

- Vehicle miles traveled (VMT)
- Speed
- Road type
- Fleet composition

### Previous RTP

- Emissions decreased slightly per capita
- Did not assume strong EV adoption

### New RTP

Assumes **state law requiring 100% EV sales by 2035**.

Key modeling assumptions:

- Fleet turnover happens gradually
- Vehicles retire at around **30 years**
- New vehicles become electric after 2035

Result:

Forecast shows **major emissions reductions by 2050**.

This is recognized as a **strong assumption**.

---

# 8. Equity Analysis

The model supports equity analysis by separating outputs by:

- Equity Focus Areas (EFAs)
- Income
- Demographics (base year)

Measures include:

- Transit access
- Accessibility changes
- Mode share differences

### Current Limitation

Race is **not forecasted in future scenarios**.

The region is exploring:

Integration through macroeconomic models.

---

## Parcel-Level Detail

Because the model operates at a parcel level, results can be aggregated to:

- Census tracts
- Growth centers
- High-capacity transit areas
- Custom geographies

---

# 9. Why This Level of Complexity Is Needed

Reasons include:

- Rapid regional growth
- Washington State Growth Management Act
- Strong connection between land use and transportation planning
- Significant transit investment
- Diverse travel behavior patterns

In more static, auto-dominated regions, a **four-step model may be sufficient**.

However, for the PSRC region:

**Integrated land use + travel modeling is necessary.**

---

# 10. Big Themes of the Session

## 1. Integration Is Critical

Land use and travel behavior influence each other continuously.

---

## 2. Activity-Based Modeling Provides Richer Insights

Compared to four-step models, ABMs:

- Use individual-level data
- Provide more detailed outputs
- Support equity analysis
- Support emissions analysis
- Capture behavioral realism

---

## 3. Everything Is Probabilistic

The model:

- Does not deterministically predict outcomes
- Simulates likely outcomes
- Uses utilities and probabilities
- Reflects uncertainty in human behavior

---

## 4. These Models Are Computationally Expensive

Full regional integrated runs:

- Can take multiple days
- Require careful coordination
- Are sensitive to system interruptions

---

# Final Takeaway

This session moves from:

High-level travel modeling concepts  
→ Detailed explanation of activity-based modeling  
→ Deep integration of land use, travel behavior, emissions, equity, and economic forecasting.

**Core idea:**

The region uses a tightly integrated **land use and activity-based travel modeling framework** to simulate how individuals make daily decisions under future growth, policy, and infrastructure scenarios.

This supports:

- Long-range planning
- Emissions reduction
- Equity analysis