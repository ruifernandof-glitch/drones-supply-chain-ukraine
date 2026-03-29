# drones-supply-chain-ukraine
# Analysis of the Drone Supply Chain: Ukraine (2022-2025)

## Overview
This repository contains the replication package for the study of the Ukrainian drone supply chain using trade data from the **UN Comtrade Database**. The project focuses on identifying key suppliers and the network structure of components across three macro-categories:
1. Final Drones and Parts
2. Power, Propulsion, and Physical Electronics
3. Communication, Navigation, and Control

## Repository Structure
- `scripts/`: Contains `script.R`, the main R script for data extraction, cleaning, and HHI (Hirschman-Herfindahl Index) calculation.
- `data/`: 
    - `nodes_2022_2024_panel_gephi.csv`: Processed node list for Gephi.
    - `edges_2022_2024_panel_gephi.csv`: Weighted edge list (trade flows) with temporal attributes.
- `results/`: (Optional) Directory for exported tables and network visualizations.

## Requirements
### Software
- **R** (version 4.0 or higher recommended)
- **Gephi** (for network visualization)

### R Packages
The script automatically checks and installs the following dependencies:
`comtradr`, `dplyr`, `tidyr`, `igraph`, `writexl`, `janitor`, etc.

## How to Replicate

### 1. Data Extraction (R)
1. Open `scripts/script.R` in RStudio.
2. **API Key:** You will need a UN Comtrade API key. Set your key using:
   ```r
   comtradr::set_comtrade_key("YOUR_API_KEY")
