# Travel Modeling Class 6: Running Soundcast  
**Date:** April 14, 2026

---

## Overview

This session covers:
- What the Soundcast model is  
- Where it runs  
- How to navigate and execute it  

---

## 1. Soundcast GitHub Repository

The main repository is hosted on :contentReference[oaicite:0]{index=0} and contains all model code.

### Branches

#### Main Branch
- Uses **Daysim**  
- Used for the Regional Transportation Plan (RTP)  

#### Development Branch
- Incorporates **ActivitySim**  

---

### Documentation

#### Wiki Page
Includes:
- Model design overview  
- Core components:
  - Demand side  
  - Trip assignment  
  - Submodels  

#### Truck Modeling
- Freight trips  
- External trips (outside ↔ inside region)  

#### Model Execution Explanation
- Describes what happens when the model is run  

---

### Airport Modeling

- Treated as an **employment location** (jobs-based attraction)  
- Separate module tracks:
  - Trips **to** the airport  
  - Trips **from** the airport  

---

### Supplemental Trips

Includes:
- Airport trips  
- Freight (truck) trips  
- External travel:
  - People traveling into the region  
  - People traveling out of the region  

---

### Practical Usage

- Designed for use by consultants  
- Can be run with minimal assistance using documentation  

---

### PSRC Website Documentation

- Somewhat outdated  
- Focused on Daysim  
- Still useful for background context  

---

## 2. Model Structure & Inputs

### Core Inputs

- **Land use information**
  - Synthetic population  
  - Parcel data  

- **Configurations**
  - Control model behavior  

- **Lookup tables**
  - Define outputs (files and folders)  

---

### Future Updates

- ActivitySim release will require documentation updates  
- Codebase supports both Daysim and ActivitySim  
- RTP 2026–2050:
  - Based on 2023 base year (Daysim)  

---

## 3. Configuration Files

### Input Configuration File

Controls overall model settings.

#### Main Inputs
- Model year  
- Base year  
- Land use inputs  
- Network inputs  
- `soundcast_inputs_dir`  
- `abm_model` (Daysim or ActivitySim)  

---

### Model Execution Controls

- Toggle switches to enable/disable components  
- Capabilities:
  - Turn components on/off  
  - Restart model mid-process  

#### Typical Usage
- **First run:** full model execution  
- **Testing:** run partial components  

---

### Other Controls

- Mode paths and types:
  - Autonomous vehicles (experimental)  
  - Kiss-and-ride (drop-off at transit)  

- Rarely modified  

---

### Pricing

- Distance pricing:
  - Not used in RTP runs  
  - Previously used for sensitivity testing  

---

## 4. Running Soundcast

### Setup

- Clone the repository  
- Requirements:
  - Sufficient RAM (>256 MB)  
  - Disk space (>175 GB)  
  - Access to **Emme** transportation modeling software  

- Typically runs on modelstation machines  

---

### Directory Structure

#### Soundcast Inputs Directory
- At PSRC, typically stored on the **R drive**  
- Can be located elsewhere if specified  
- Must follow required naming and folder structure  

---

### Folder Structure

- Base year folder  
- DB folder  
- Land use folder  
- Networks folder  

---

## 5. Folder Details

### Base Year Folder

Contains:
- `all_streets_links.csv` and `all_streets_nodes.csv`
  - High-resolution network for short trips and accessibility  

- Observed survey data:
  - Stored as `.tsv` files  

---

### DB Folder

- `soundcast_inputs_2023.db`

Includes:
- Parcel geography  
- Aggregation geographies  
- Truck model coefficients  
- Observed data and static parameters  

---

### Land Use Folder

- Specified in the input configuration  
- Organized by scenario year  

#### Example Scenario
- `23_on_23_v3`
  - 2023 data on 2023 parcels (version 3)  

Includes:
- Synthetic population (households and persons)  
- UrbanSim parcel data  

#### Notes
- Land use and networks vary across runs  
- DB and base year inputs are relatively stable  

---

### Networks Folder

- Built using the network builder tool  
- Consistent structure across years  

Includes:
- Transit fare files  
- Roadway files  
- Shapefiles  
- Transit data  
- Supporting network calculation files  

---

## 6. After Running Soundcast

### Logs

- Located in: `outputs/logs/`  

Each run includes:
- Settings folder  
- `input_settings.txt`
  - Records all input parameters used  

---

## 7. Detailed Outputs

### Daysim Folder

Contains demand model results:
- `person.tsv`  
- `household.tsv`  
- `trip.tsv`  
- `tour.tsv`  
- `person_day.tsv`  

#### Notes
- Readable with:
  - `pandas`  
  - `polars` (faster)  

---

### Data Details

- Household and person data:
  - Derived from UrbanSim synthetic population  

- Household file:
  - Includes number of tours generated  

- Tour and trip files:
  - Represent simulated behavioral decisions  

---

## 8. Network Results

### Link-Level Outputs

- Each row represents a network link  
- Includes multiple attributes  

### Key Metrics

- Traffic volumes  
- Vehicle miles traveled (VMT)  

### Breakdown

- By mode:
  - SOV (single-occupancy vehicle)  
  - HOV (high-occupancy vehicle)  

- By value of time:
  - Low  
  - Medium  
  - High  

---

## 9. Additional Output Folders

### Summary Folder
- Aggregated model results  

---

### Supplemental Folder

Includes results for:
- Airport trips  
- Freight trips  
- External travel  

**Note:**  
Runs separately from Daysim  

---

### Transit Outputs

- Boardings by:
  - Route  
  - Mode  
  - Line  

---

### Validation Metrics

- Includes checks for:
  - Network performance  
  - Demand model outputs  

---

## Big Picture

- Soundcast integrates land use, networks, and behavior into a unified model  
- Highly configurable through input files and scenario definitions  
- Produces both detailed and aggregated outputs  
- Supports planning, forecasting, and policy evaluation at a regional scale  