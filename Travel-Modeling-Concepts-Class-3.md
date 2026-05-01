March 3, 2026
Travel Modeling Class 3
Data for Modeling

# 1. Core Idea: Travel Models Simulate Supply & Demand
Travel demand models estimate how people travel based on:
Demand (Why people travel)
People travel because they need to do things, such as:
•	Work
•	Go to school
•	Run errands like shopping
•	Socialize and recreate
Choices driven by:
•	Land use & demographics
•	Behavioral characteristics
•	Locations, availability of activities
To estimate demand, models need to know:
•	Where people live
•	Where jobs and activities are located
•	Household characteristics (income, size, etc.)
•	Variations by trip purpose and time of day
 
Supply (What enables travel)
The transportation system that allows trips to occur:
Roadway Supply
•	Network connectivity
•	Capacity (lanes)
•	Speed limits/design speeds
•	Congestion levels
•	HOV/HOT lanes
•	Toll costs
Transit Supply
•	Station locations
•	Frequency (headways)
•	Travel times
•	Fares
•	Level of service
 
Supply–Demand Relationship
•	Increasing roadway capacity can create induced demand (more people choose to travel).
•	Higher demand can create pressure to expand infrastructure.
•	The system seeks equilibrium where supply and demand balance.
 
# 2. What Data Goes Into a Travel Model?
Travel models combine:
•	Demographics & land use
•	Behavior
•	Transportation system characteristics
Key Land Use/Demographic Inputs
•	Population
•	Employment (by sector)
•	Household composition
•	Income distribution
•	Retail & school locations
•	Special generators (airports, stadiums, military bases)
•	Number of nearby households
Important Modeling Concepts
•	Size Term
Measures how attractive a destination is for a trip purpose.
Example: More restaurant jobs → more modeled trips to eat out.
•	Logsum
Represents overall accessibility and attractiveness of travel options.
•	Models typically focus on:
o	Weekday travel
o	Peak travel periods
o	Large-scale patterns (not small individual details)
 
# 3. Geographic Units Used in Modeling
Travel models simplify geography into zones:
Smallest to Largest:
•	Building
•	Parcel
•	MAZ (Micro Analysis Zone)
o	Similar to census blocks
o	Finer than TAZ
o	Used in PSRC’s Activitysim implementation
•	TAZ (Travel Analysis Zone) – used for assignment and in 4-step modelss
o	Contains socioeconomic & demographic data
o	Smaller than census tracts
o	Used for calculating travel times and costs
o	Has a centroid
o	Includes intrazonal travel time (within-zone trips)
o	Designed for computational efficiency
o	Example: PSRC system has ~4,000 TAZs (updated in 2010)
o	Some subregions (e.g., Bellevue–Kirkland–Redmond) use smaller TAZs
•	FAZ (Forecast Analysis Zone)
o	Larger than TAZ, used by Urbansim
o	Mostly used for calibration
•	District level
o	Broad planning scale
o	district constants used to calibrate behavior such as workplace location for when too many workers are leaving Kitsap County, for instance
 
# 4. Data Sources for Demand
Common data sources include:
•	Decennial Census
•	American Community Survey (ACS)
•	PUMS (Public Use Microdata Sample)
•	PUMS and ACS used to generate synthetic population data
•	CTPP (now ACTS data)
•	Household travel surveys (national and usually locally collected) for model estimation and calibration
These datasets provide socioeconomic and travel pattern inputs for modeling.
 
# Big Picture
Travel demand models:
•	Estimate how and why people travel
•	Balance supply and demand
•	Use simplified geographic zones (TAZs)
•	Focus on weekday peak travel
•	Support infrastructure planning and policy analysis
They are powerful for large-scale forecasting but intentionally simplify smaller-scale detail.

