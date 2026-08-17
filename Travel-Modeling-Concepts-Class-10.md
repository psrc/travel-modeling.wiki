# Synthetic Population

- **What is a synthetic population?**
  - A list of households and persons used by models to predict choices
  - Used by SoundCast and UrbanSim
  - Need to create a synthetic list of households and persons that resembles the demographics of the modeled area
  - We know the general makeup of zones/block groups:
    - Age
    - Vehicle distribution
    - Other demographic characteristics
  - The synthetic population process creates the detailed population used by the models

- **Outputs from PopulationSim**
  - `synthetic_persons.csv`
  - `synthetic_households.csv`

- **Data needed to create the synthetic population**
  - Detailed Census information
    - `seed_persons.csv` — PUMS data
    - `seed_households.csv` — PUMS data
  - **PUMA geography**
    - Large geographic areas, e.g. Northeast Seattle
  - **Block groups**
    - Want to generate households and persons for each block group that match the control totals
  - **Geographic crosswalk**
    - Shows which block groups are associated with each PUMA
  - **`OFM_controls.csv`**
    - Control data at the block-group level
    - Based on ACS data adjusted to match OFM population estimates
    - OFM = Office of Financial Management
    - We trust OFM population numbers more than Census numbers
  - **`Controls.csv`**
    - Controls are ordered by relative importance

- **Validation**
  - Compare the synthetic population to the original controls at the block-group level
  - Check how well the synthetic population matches the variables we are controlling for

## Tools

- **PUMS**
  - Provides more detailed data than what is available in standard ACS tables
  - PUMS = Public Use Microdata Sample
  - Roughly 1% of the population
  - ACS = American Community Survey; roughly 1–2% of people respond

- **Census Getter**
  - Tool written by Stefan
  - Gets and organizes ACS tables
  - Gets the data required for PopulationSim
  - Automates parts of the process
  - Generates inputs for PopulationSim

- **SoundCast Land Use Scenario Builder**
  - Related tool that uses PopulationSim and Census Getter
  - Helps process land-use scenarios for SoundCast
  - Builds controls and runs PopulationSim for the scenario
  - Goal is for the land use to be represented demographically
  - Demographic distributions come from the model rather than directly from ACS

- **Potential future use**
  - Pick specific zones and make changes to see how outputs change
  - Test growth in certain areas
  - Explore how changes in land use affect the synthetic population and model results