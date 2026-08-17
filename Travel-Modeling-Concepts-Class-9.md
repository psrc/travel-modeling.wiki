# SoundCast Estimation Data Processing

## 1. Overview

The estimation process is used to:

- Prepare survey data for modeling
- Estimate model coefficients
- Calibrate the model
- Validate the results
- Ensure that modeled behavior reasonably reflects observed travel behavior

The general process is:

1. Clean and process survey data
2. Convert the survey data into the format needed by the model
3. Estimate model coefficients
4. Run the model using those coefficients
5. Compare model results against observed data
6. Calibrate the model if results are significantly different from expectations

---

## 2. Survey Conversion Process

Household Travel Survey (HTS) data needs to be cleaned and reformatted before it can be used by SoundCast.

There is a broader data-cleaning pipeline that prepares the survey data, followed by additional processing within the modeling workflow.

The general process is:

**Raw survey data → Data cleaning → Survey conversion → Feature creation → Model-ready data**

The goal is to take data that has been cleaned by the data science team and feed it into the SoundCast model stream in the appropriate format.

### Survey Conversion on GitHub

The **survey conversion** code is maintained in GitHub and is used to transform survey data into formats that can be used for model estimation and validation.

Some of the processing includes:

- Renaming labels
- Reformatting modes
- Standardizing variables
- Adding features
- Converting survey data into the formats required by ActivitySim and Daysim

For example:

- **Skateboarding** may be grouped into the broader **"Bike"** mode category.

A group of MPOs is working together on this effort to convert household travel survey data into usable, standardized formats.

The process is complicated, and there are relatively few examples or established workflows for doing this work. Consultants perform much of the development work involved in survey processing and model estimation.

---

## 3. Travel Diary Survey Tools

**TravelDiarySurveyTools** provides a pipeline for processing and reformatting survey data so that it can be used by ActivitySim and Daysim.

Joanne is working on this tool.

The pipeline performs several important functions.

### Joint Travel

Joint travel allows ActivitySim to identify people from the same household who are traveling together.

This is important because multiple people from the same household may participate in the same trip.

### Linking Trips

The process can identify trips that should be connected into a single travel sequence.

For example:

- Walk to bus
- Bus to work

These individual movements can be linked together to represent the complete journey to work.

### Extracting Tours

The process also extracts **tours** from the trip data.

This involves:

1. Taking individual trips
2. Identifying the sequence of activities
3. Grouping trips into tours
4. Creating the appropriate tour records

Tours provide a higher-level representation of a person's travel pattern.

### Applying Weights

Survey weights are applied to:

- Trip records
- Person records
- Household records

Weighting allows the survey sample to better represent the population totals that the model needs to reproduce.

### Output Formatting

The pipeline ultimately produces data in the correct formats for use by:

- ActivitySim
- Daysim
- Model estimation
- Model validation

---

# 4. Estimating Model Coefficients

Model estimation is the process of determining the **coefficient values** that describe how different factors influence people's travel choices.

For example, a mode choice model may need to determine how much people value or respond to:

- Travel time
- Travel cost
- Transit availability
- Other characteristics of the alternatives

### Logit Model Estimation

To estimate a logit model, we need information about:

- The choice that a person actually made
- The other alternatives that were available
- The characteristics or "weights" of those alternatives

For example, if a person chose to drive, the estimation data needs to describe:

- Driving
- Transit
- Walking
- Biking
- Other available alternatives

The model then evaluates why the observed choice was selected over the other alternatives.

### Skims

**Skims** provide information about the characteristics of different travel alternatives.

They allow the model to compare alternatives based on factors such as:

- Travel time
- Travel distance
- Cost
- Other attributes

Skims provide the information needed to evaluate the alternatives and perform the calculations required for model estimation.

### Maximum Likelihood Estimation

The logit estimation process uses a **maximum likelihood** approach.

The algorithm searches for coefficient values that maximize the likelihood of observing the choices that occurred in the survey data.

In simplified terms:

> Find the coefficient values that make the observed travel choices as likely as possible.

---

# 5. Estimation vs. Calibration

Estimation and calibration are related but serve different purposes.

## Estimation

**Estimation is about determining the model coefficients from observed data.**

The goal is to:

- Use survey data to estimate relationships between travel choices and their influencing factors
- Determine coefficient values
- Represent observed travel behavior statistically

A key part of estimation is **getting the numbers to represent the population and observed behavior appropriately**.

## Calibration

**Calibration is about adjusting the model so that its results match observed or expected outcomes.**

The general process is:

1. Estimate the coefficients.
2. Run the model using those coefficients.
3. Compare model results with observed data.
4. Identify significant differences.
5. Adjust/calibrate the model.
6. Run the model again.
7. Repeat as needed.

In simplified terms:

- **Estimation:** Determine the coefficients from the data.
- **Calibration:** Adjust the model so the results match reality.

If the initial model results are significantly different from observed data, the model can be recalibrated.

---

# 6. Overall Estimation Workflow

The overall workflow can be summarized as:

```text
Household Travel Survey Data
            ↓
       Data Cleaning
            ↓
     Survey Conversion
            ↓
   Add / Reformat Features
            ↓
   ActivitySim / Daysim Data
            ↓
       Apply Weights
            ↓
     Prepare Estimation Data
            ↓
      Calculate Skims
            ↓
    Estimate Logit Models
            ↓
    Estimate Coefficients
            ↓
       Run SoundCast
            ↓
    Compare to Observed Data
            ↓
         Calibration
            ↓
     Validate Model Results
