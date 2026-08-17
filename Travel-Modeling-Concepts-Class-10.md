# Synthetic Population

## 1. What Is a Synthetic Population?

A **synthetic population** is a list of households and persons that is used by travel and land-use models to predict the choices people make.

SoundCast and UrbanSim use synthetic populations to represent the people and households living in the modeled region.

The synthetic population needs to resemble the actual demographics of the area being modeled.

For example, we may know the general characteristics of a geographic area, such as:

- Age distribution
- Number of vehicles
- Household size
- Other demographic and household characteristics

The synthetic population process uses this information to create a detailed list of households and persons that statistically represents the population of the modeled area.

In simple terms:

> **Synthetic population = a modeled list of households and people that resembles the real population and can be used by the models to make travel and other choices.**

---

## 2. Why Do We Use a Synthetic Population?

The models need individual households and persons in order to predict behavior.

Rather than modeling an abstract population total, the synthetic population gives the model a detailed set of people and households with characteristics that influence their choices.

For example, a synthetic person may have characteristics such as:

- Age
- Employment status
- Household membership
- Household vehicle availability
- Other demographic characteristics

The model can then use these characteristics to predict things such as:

- Where people work
- Where they go to school
- What travel modes they use
- When they travel
- How many trips they make
- Other travel choices

The synthetic population therefore serves as the foundation for many of the individual-level decisions made by SoundCast.

---

# 3. Synthetic Population Outputs

The PopulationSim process produces two primary files:

- `synthetic_persons.csv`
- `synthetic_households.csv`

These files contain the modeled population that will be used by the downstream models.

---

# 4. Data Used to Create the Synthetic Population

Several different datasets are needed to create the synthetic population.

## Detailed Census Information

PopulationSim uses detailed census-based data, including:

- `seed_persons.csv`
- `seed_households.csv`

These seed files are based on **PUMS** data.

### PUMS

**PUMS** stands for **Public Use Microdata Sample**.

PUMS provides much more detailed individual and household information than standard published ACS tables.

It contains a sample of the population that can be used to create realistic combinations of household and person characteristics.

PUMS represents roughly **1% of the population**.

The **American Community Survey (ACS)** is also a sample-based dataset, with roughly 1–2% of people responding depending on the specific survey and geography.

---

# 5. Geographic Structure

The synthetic population process combines detailed person and household records with geographic control totals.

## PUMA Geography

**PUMA** stands for **Public Use Microdata Area**.

PUMAs are relatively large geographic areas. For example, a PUMA might cover a large portion of Northeast Seattle.

PUMS data is available at the PUMA level.

However, SoundCast needs a much finer geographic representation.

## Block Groups

The goal is to generate a list of households and persons for each **block group** that matches the demographic characteristics required for that block group.

The process therefore needs to connect:

**PUMA → Block Group → Synthetic Households and Persons**

A **geographic crosswalk** is used to identify the relationship between PUMAs and block groups.

The crosswalk tells the model which block groups are associated with each PUMA.

---

# 6. OFM Controls

The primary control data is contained in:

`OFM_controls.csv`

OFM stands for the **Office of Financial Management**.

These controls describe what we know about the population at the block-group level.

The control data is based on ACS data that has been adjusted to match OFM population estimates.

OFM population numbers are generally trusted more than Census population numbers for this purpose because they provide the population estimates used by the region.

The synthetic population is generated so that its demographic characteristics match these control totals.

---

# 7. Control Variables

The controls are organized according to their **relative importance**.

These control variables tell PopulationSim what characteristics the synthetic population needs to reproduce.

The process attempts to create households and persons that collectively match the known characteristics of each geographic area.

For example, the controls may specify characteristics related to:

- Population
- Household characteristics
- Age
- Vehicle availability
- Other demographic variables

The synthetic population is then generated to match these distributions as closely as possible.

---

# 8. Validating the Synthetic Population

After generating the synthetic population, we can compare it against the original control data.

The comparison is performed at the **block-group level**.

The goal is to determine how closely the synthetic population reproduces the variables that we are controlling for.

For example:

**Original controls → PopulationSim → Synthetic population → Compare results**

If the synthetic population closely matches the control totals, we have greater confidence that the population is being represented appropriately.

This provides an important validation step before the synthetic population is passed into the travel models.

---

# 9. Tools Used to Create the Synthetic Population

Several tools support the synthetic population workflow.

## Census Getter

**Census Getter** is a tool written by Stefan that retrieves and organizes ACS tables.

It:

- Gets the census data required by PopulationSim
- Organizes the data into the necessary format
- Automates portions of the data preparation process
- Generates inputs for PopulationSim

In simplified terms:

> **Census Getter → prepares census/ACS data → PopulationSim inputs**

---

## PopulationSim

**PopulationSim** is the tool used to generate the synthetic population.

It takes:

- PUMS seed households and persons
- Geographic information
- OFM controls
- Other control variables

and generates:

- `synthetic_households.csv`
- `synthetic_persons.csv`

The resulting synthetic population is designed to match the known demographic characteristics of each geographic area.

---

# 10. SoundCast Land Use Scenario Builder

The **SoundCast Land Use Scenario Builder** is a related tool that uses PopulationSim and Census Getter to help process land-use scenarios for SoundCast.

It can be used to:

- Build control totals
- Process a land-use scenario
- Run PopulationSim for that scenario
- Create a synthetic population that represents the scenario's land use

The goal is for the modeled land use to be represented appropriately in terms of its demographics.

An important distinction is that the demographic distributions used in a land-use scenario can come from the **model itself**, rather than directly from ACS data.

This allows the synthetic population to reflect the demographic characteristics of the modeled land-use scenario.

---

# 11. Potential Future Applications

The land-use and synthetic population tools could also be useful for scenario testing and learning.

For example, we could:

1. Select a set of zones.
2. Make changes to the land use in those zones.
3. Generate a new synthetic population.
4. Run the model.
5. Compare the results with the original scenario.

This could be used to test questions such as:

- What happens if a particular area experiences additional growth?
- How does growth in one part of the region affect travel behavior?
- How do demographic changes affect transportation demand?
- What happens when development is concentrated in specific areas?

This provides a way to experiment with different growth scenarios and understand how changes in land use and demographics propagate through the transportation model.
