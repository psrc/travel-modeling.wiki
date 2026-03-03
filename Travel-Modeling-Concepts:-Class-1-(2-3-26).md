# Travel Modeling Class 1
**February 3, 2026**

---

## 1. Models Are Used to Represent Human Behavior

Travel models are a means of modeling behavior by examining how individuals, households, and firms make decisions.

The latest travel models (**activity-based models**) are **stochastic (probabilistic)** rather than deterministic. These models help us understand relationships affecting choices, such as how income and the number of children in a household determine vehicle ownership.

Stochastic models reflect observed distributions from sources such as **household travel surveys**.

This stochastic nature is a strength of activity-based models compared to older deterministic **4-step models**.

---

## 2. Types of Travel Models

### 4-Step Model
A long-standing, simpler, deterministic framework:

1. Trip generation  
2. Trip distribution  
3. Mode choice  
4. Assignment  

**Characteristics**
- Easier to maintain  
- Runs faster  
- Requires fewer data inputs  
- Often sufficient for smaller or static regions  

---

### Activity-Based Models
More complex, data-intensive, and probabilistic.

**Key features**
- Tour-based rather than trip-based  
- Uses synthetic populations  
- Simulates individual decisions during a typical travel day  
- More realistic and policy-sensitive
- Greater detail for transit and non-motorized travel  

**Challenges**
- Requires extensive calibration with household travel surveys and observed data  
- Longer runtimes (can take up to ~24 hours)

---

### Alternative Approaches
Private “black box” models using passive data such as:
- Cell phone location data  
- Machine learning methods  

These models:
- Can be useful in some contexts  
- Are less transparent  
- May sometimes overpromise capabilities  

They can support activity-based models as **additional calibration data sources**.

---

## 3. Four-Step Model Components

Activity-based and 4-step models share some steps but differ in framework.

### Trip Generation
Estimate trips by zone for different purposes:
- Home-based work  
- Non-home-based trips  
- Other trip purposes  

Models are often simple **cross-classification models** derived from survey data and based on limited variables like household size, workers, and income.

Example:
- Household size of 1 with medium income → 0.7 work trips per household  
- Household size of 2 with medium income → 1.3 work trips per household  

Each zone has:
- **Productions** (~trip origins)
- **Attractions** (~trip destinations)

These depend on:
- Households
- Jobs
- Rates estimated by trip purpose

---

### Trip Distribution
Assign trips spatially using **gravity models**  
(closer destinations are generally more attractive).

This is an **iterative process** updated with **skims**:
- Origin–destination (OD) travel times
- Travel costs

---

### Mode Choice
Based on **discrete choice models**.

Each mode has a **utility** based on:
- Travel time
- Cost
- Value of time
- Individual characteristics like income and personal preferences

---

### Route Assignment / Network Loading
Simulates route choices under congestion.

Goal:
Find an **equilibrium** where travelers cannot improve their travel time by switching routes.

Results feed back into:
- Trip distribution
- Mode choice

---

### Calibration and Validation
Model outputs are compared with real-world observations:
- Traffic counts
- Transit ridership
- Survey data

Model parameters are adjusted to improve accuracy, such as:
- Auto ownership
- Household trip rates by purpose

Calibration may use:
- Local survey data
- Coefficients from other regions if local data is limited

---

### Tours vs Trips
Activity-based models use **tours** rather than isolated trips.

A tour is:
A sequence of trips connected to activities during the day.

This produces a more realistic representation of:
- Daily behavior
- Policy impacts

---

## 4. Purpose and Use of Models

Travel models are **not perfect predictions**.  
They are tools for **scenario testing**.

Key question:
How do changes affect behavior?

Examples:
- Congestion pricing
- New transit lines
- Population growth and land use patterns

---

## 5. Key Concepts and Takeaways

- Models are simplifications  
  > “All models are wrong, some models are useful.”

- Behavioral realism matters
- Probabilistic, tour-based models better reflect real behavior
- Calibration is labor-intensive but essential
- Data quality is critical

Important data sources:
- Travel surveys
- Synthetic populations
- Observed traffic and transit data

Activity-based models allow:
- More detailed policy analysis
- More intuitive understanding of impacts

---

## Bottom Line

Activity-based models provide a richer, probabilistic, and policy-sensitive representation of travel behavior compared to traditional 4-step models.

However, they require:
- More data
- More calibration
- More computing resources

They are best used as **planning and scenario-testing tools**, not perfect predictions.