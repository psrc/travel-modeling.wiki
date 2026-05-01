# Travel Modeling Class 3: Data for Modeling  
**Date:** March 3, 2026

---

## 1. Core Idea: Travel Models Simulate Supply & Demand

Travel demand models estimate how people travel based on two key components:

### Demand (Why People Travel)

People travel because they need to perform activities such as:
- Work  
- School  
- Shopping and errands  
- Social and recreational activities  

These choices are influenced by:
- Land use and demographics  
- Behavioral characteristics  
- Location and availability of activities  

To estimate demand, models require:
- Residential locations  
- Job and activity locations  
- Household characteristics (income, size, etc.)  
- Variations by trip purpose and time of day  

---

### Supply (What Enables Travel)

The transportation system that allows trips to occur.

#### Roadway Supply
- Network connectivity  
- Capacity (number of lanes)  
- Speed limits / design speeds  
- Congestion levels  
- HOV/HOT lanes  
- Toll costs  

#### Transit Supply
- Station locations  
- Service frequency (headways)  
- Travel times  
- Fares  
- Level of service  

---

### Supply–Demand Relationship

- Increasing roadway capacity can induce additional demand (more travel).  
- Higher demand can create pressure to expand infrastructure.  
- The system tends toward an equilibrium where supply and demand balance.  

---

## 2. What Data Goes Into a Travel Model?

Travel models integrate:
- Demographics and land use  
- Behavioral factors  
- Transportation system characteristics  

### Key Land Use / Demographic Inputs
- Population  
- Employment (by sector)  
- Household composition  
- Income distribution  
- Retail and school locations  
- Special generators (airports, stadiums, military bases)  
- Number of nearby households  

---

### Important Modeling Concepts

#### Size Term
Measures how attractive a destination is for a specific trip purpose.  
- Example: More restaurant jobs → more modeled trips for dining  

#### Logsum
Represents overall accessibility and attractiveness of available travel options.  

---

### Typical Model Focus
- Weekday travel  
- Peak travel periods  
- Large-scale patterns (not individual-level detail)  

---

## 3. Geographic Units Used in Modeling

Travel models simplify geography into zones, ranging from small to large:

- **Building**  
- **Parcel**  

### MAZ (Micro Analysis Zone)
- Similar to census blocks  
- Smaller than TAZ  
- Used in PSRC’s ActivitySim implementation  

### TAZ (Travel Analysis Zone)
- Used for assignment and in 4-step models  
- Contains socioeconomic and demographic data  
- Smaller than census tracts  
- Used to calculate travel times and costs  
- Includes a centroid  
- Accounts for intrazonal travel (within-zone trips)  
- Designed for computational efficiency  
- Example: PSRC system has ~4,000 TAZs (updated in 2010)  
- Some subregions (e.g., Bellevue–Kirkland–Redmond) use smaller TAZs  

### FAZ (Forecast Analysis Zone)
- Larger than TAZ  
- Used in UrbanSim  
- Primarily used for calibration  

### District Level
- Broad planning scale  
- District constants help calibrate behavior  
  - Example: Adjusting workplace location when too many workers leave a region (e.g., Kitsap County)  

---

## 4. Data Sources for Demand

Common data sources include:
- Decennial Census  
- American Community Survey (ACS)  
- Public Use Microdata Sample (PUMS)  
- Census Transportation Planning Products (CTPP / ACTS)  
- Household travel surveys (national and local)  

**Notes:**
- ACS and PUMS are used to generate synthetic populations  
- Travel surveys are critical for model estimation and calibration  

---

## Big Picture

Travel demand models:
- Estimate how and why people travel  
- Balance transportation supply and demand  
- Use simplified geographic units (e.g., TAZs)  
- Focus on weekday and peak-period travel  
- Support infrastructure planning and policy decisions  

**Key Insight:**  
These models are powerful for large-scale forecasting but intentionally simplify fine-grained individual behavior.