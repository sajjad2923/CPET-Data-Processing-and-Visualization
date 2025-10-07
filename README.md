# PET Data Processing and Visualization

This repository processes **Potential Evapotranspiration (PET)** data for future climate scenarios (SSP4.5 and SSP8.5) from CMIP6 models. The code calculates the **mean**, **standard deviation**, and **uncertainty** (±1 standard deviation) for each year in the dataset, and then visualizes these values in a plot.

## Key Features:

- **Mean and Uncertainty Calculation**: For each year, the code calculates the **mean PET** and its uncertainty (standard deviation) for both SSP4.5 and SSP8.5 scenarios.
- **Visualization**: The code plots the **mean PET values** for both scenarios and fills the uncertainty range (upper and lower bounds) with shaded areas.
- **Output**: The plot is saved as a PNG file for further analysis or presentation.

## Data Processing Overview:

1. **PET Data**: The code reads PET data from an Excel file and processes the data for each climate scenario.
2. **Mean & Standard Deviation**: The code calculates the **mean** and **standard deviation** for each year in the dataset.
3. **Uncertainty Visualization**: Uncertainty is visualized as a shaded area representing ±1 standard deviation around the mean PET.

## How to Use:

1. **Clone or Download** this repository:

   ```bash
   git clone https://github.com/yourusername/PET-Data-Processing-and-Visualization.git
2. **Process on Local Computer**
- Process your model output for individual scenarios and then collect them in one Excel file. 
- Make a Separate sheet for SSP4.5, SSP8.5, or any scenario.
- Arrange individual PET outputs in particular columns. This code automatically picks the models, prepares their averages, and draws a variability plot.

   **It helps those who are working on SWAT or any model for annual or monthly PET assessment**
   
