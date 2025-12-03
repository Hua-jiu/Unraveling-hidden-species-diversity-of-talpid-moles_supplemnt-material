# Hidden Diversity of Talpid Moles — Supplementary Materials

This repository contains supplementary data and code for the paper "Unraveling hidden species diversity of talpid moles using phylogenomics and skull-based deep learning." It includes phylogenomic data (UCE loci alignments) and morphometric analyses of talpid mole skulls (Parascaptor, Euroscaptor) using both geometric and measurement-based approaches.

## Overview
- **Phylogenomic data**: Alignments of 2989 UCE loci across 66 species for phylogenetic reconstruction.
- **Geometric morphometrics** (ventral cranium outlines): EFA, PCA, CVA, and visualization.
- **Measurement-based morphometrics**: Data cleaning, statistics, log10 transformations, PCA/CVA analyses, and visualization.

## Directory Structure

### `alignments_data/`
Contains phylogenomic data for the study:
- `2989_genes_66_taxon.zip`: Alignments of 2989 UCE (Ultra-Conserved Element) loci across 66 species.

### `geometric_morphometrics/`
Ventral skull outline-based morphometric analyses:
- `Parascaptor_V_JPG/`, `Euroscaptor_V_JPG/`: Raw ventral skull images (one per specimen).
- `Parascaptor_V_JPG_OUT/`, `Euroscaptor_V_JPG_OUT/`: Processed single-specimen outline outputs.
- `R_Data/`: Pre-saved R workspaces (`Parascaptor_skull_ventral.RData`, `Euroscaptor_skull_ventral.RData`) for fast reproduction of results.
- `testcode-ventral.Rmd`: Complete workflow R Markdown script for outline extraction, EFA, PCA, CVA, and visualization.

### `measurement-based_morphometrics/`
Cranial measurement-based morphometric analyses:
- `Parascaptor.R`, `Euroscaptor.R`: Analysis scripts for measurement-based morphometrics (including PCA, CVA, convex hull visualization).
- `Parascaptor_1023.xlsx`, `euroscaptor_1023.xlsx`: Raw cranial measurement tables.
- `para_log10.xlsx`, `euroscaptor_log10.xlsx`: Log10-transformed measurement data for analyses.

### Other Files
- `LICENSE`: License information for this repository.
- `README.md`: This documentation file.


## Usage and Workflow

### Phylogenomic Analyses
1. Extract `alignments_data/2989_genes_66_taxon.zip` to access individual UCE locus alignments.
2. Use phylogenetic software (e.g., RAxML, IQ-TREE, ASTRAL) for concatenated or coalescent-based tree inference.
3. Apply species delimitation methods (e.g., BPP, STACEY) using these alignments.

### Geometric Morphometrics
1. **Quick start with pre-computed results**: Load `.RData` files from `geometric_morphometrics/R_Data/` in R for instant access to all analyses.
   ```r
   load("geometric_morphometrics/R_Data/Parascaptor_skull_ventral.RData")
   load("geometric_morphometrics/R_Data/Euroscaptor_skull_ventral.RData")
   ```

2. **Full pipeline from raw images**: Open and run `geometric_morphometrics/testcode-ventral.Rmd` in RStudio.
   - Extracts outlines from ventral skull images.
   - Performs Elliptical Fourier Analysis (EFA).
   - Conducts PCA and CVA.
   - Generates publication-quality visualizations.

3. **Required R packages**:
   ```r
   install.packages(c("outlineR", "Momocs", "geomorph", "ggplot2", "dplyr",
                      "patchwork", "ggfortify", "Morpho", "shapes",
                      "tibble", "plotly"))
   ```

### Measurement-Based Morphometrics
1. Run analysis scripts in `measurement-based_morphometrics/`:
   ```r
   source("measurement-based_morphometrics/Parascaptor.R")
   source("measurement-based_morphometrics/Euroscaptor.R")
   ```

2. These scripts perform:
   - Data import and cleaning from Excel files.
   - Log10 transformation of measurements.
   - Principal Component Analysis (PCA).
   - Canonical Variate Analysis (CVA).
   - Convex hull visualization for group comparisons.

3. **Required R packages**:
   ```r
   install.packages(c("dplyr", "ggplot2", "readxl", "Morpho",
                      "MASS", "tidyr"))
   ```

## Data Format and Conventions

### Image File Naming
Skull images follow the naming convention: `Genus#species#specimenID#source#s#v.jpg`
- `#s#v`: Indicates ventral skull view.
- Special flags (e.g., `#p`): Denote specimen conditions (e.g., broken skull).

### Measurement Tables
- Excel format (`.xlsx`) containing cranial measurements.
- Both raw measurements and log10-transformed data are provided.
- Column headers indicate specific cranial dimensions measured.

### Output Files
- Processed outline files in `*_OUT/` directories correspond one-to-one with input images.
- `.RData` files contain complete analysis objects and can be loaded for immediate visualization or further analysis.

## System Requirements
- **R** >= 4.2
- **RStudio** (recommended for `.Rmd` files)
- Sufficient RAM for loading all morphometric data (minimum 8GB recommended)
