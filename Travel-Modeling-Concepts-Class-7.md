# SoundCast Outputs, Uses, and Validation

- **Overall**
  - Understand:
    - What outputs the model produces
    - How we validate the model
    - How to make the data useful
    - How to pull detail out of the model
    - What we use SoundCast for

- **Outputs folder**

  - **Daysim outputs**
    - Sum of the choices that people make
    - Lists of:
      - Households
      - Persons
      - Trips
    - Outputs are primarily `.tsv` files

    - **Household-level data**
      - About 2 million households
      - Includes household characteristics such as:
        - Own/rent
        - Type of house
        - Other household characteristics

    - **Person-level data**
      - Each household has individual person records
      - Includes various characteristics for each person
      - If a person is a worker who works outside the home:
        - Model assigns a workplace parcel
        - Model distributes the most likely workplace for that person
      - Includes:
        - Time and distance to school
        - Time and distance to work
        - Transit pass availability
          - Access to a transit pass affects travel cost

    - **Trip data**
      - Used to sketch out the person's overall travel day
      - Includes the number of trips that are part of a tour
      - Example:
        - Go to work
        - Walk to get a sandwich
        - Sandwich trip is its own separate subtour
      - Trip information includes:
        - Departure time
        - Arrival time
      - Tours are a little more planned/structured than individual trips

    - Overall, there are rows for:
      - Persons
      - Households
      - Tours
      - Trips

  - **Network results**
    - Build trip tables from the Daysim data
    - Organize trip tables and assign them to the network
    - Essentially give people routes:
      - Best way for people to get where they need to go
    - Each row represents a network link/road and includes:
      - Information about the link
      - Modes allowed
      - Network class
    - Main thing we want to know:
      - **Volumes on the roadways**

- **Main use of SoundCast**
  - Main purpose is to run the **Regional Transportation Plan (RTP)**

  - **System performance**
    - System Performance Report is where a lot of the model data ends up
    - Transit outputs are similar to network outputs
    - Many outputs are automated
    - Examples:
      - Access to jobs near transit
      - Other RTP performance tables
      - Freight performance metrics
      - Other system performance measures
    - Can run the model for the RTP
    - Can run sensitivity tests

- **Data requests**
  - Cities may ask questions such as:
    - How much VMT do we have in a city?
  - Consultants use the model for:
    - Local comprehensive plans
    - Development impact plans
      - Example: What happens if there is a lot of development?
    - Corridor studies
    - Finer-grain analysis of specific projects
  - Use an **Emme worksheet** to get information for data requests
  - Can also get matrices from Emme and provide them to consultants

- **Other uses**
  - **Researchers**
    - Use the model for different research questions
    - Example: Work-from-home (WFH) trends
  - **Consultants**
    - Corridor studies
    - Finer-grain analysis of specific projects
  - **Highway projects**
    - Specific projects can use SoundCast as a starting point
  - **Other SoundCast outputs**
    - Equity Tracker
    - Access to transit
    - Other performance measures

---

# Quarto Validation and Visualization

- **Purpose**
  - Create a dashboard-looking document to:
    - Validate model coefficients
    - Compare model results with survey data
    - Visualize travel model results
  - Helps make sure things look how they should after running the model

- **2023 base year development**
  - Extensive Daysim validation against:
    - 2023 Household Travel Survey
    - Other datasets
  - Daysim has **20+ submodels**

- **Combining Jupyter notebooks with Quarto**
  - Can turn all Jupyter notebooks into a single document
  - Use **Quarto**
  - Two additional files are needed for each `.ipynb` notebook:
    - `_Quarto.yml`
    - `index.qmd`
  - Creates a multipage HTML document with Quarto visualizations

- **Validation notebooks**
  - `Validation_activitysim`
  - `Validation_daysim`
  - `Validation_networks`

- **Create_quarto_notebooks**
  - Script that runs the Quarto notebooks and renders the Jupyter notebooks
  - Loops through the notebook lists
  - Runs notebooks with input and summary settings
  - Uses `Render_quarto`
  - Can toggle which notebooks we want to run
  - Final product is a **Quarto HTML**

- **SoundCast RTP Summary**
  - Contains the results that will be sent into the **System Performance RTP Summary**