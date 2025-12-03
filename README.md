# Hidden Diversity of Talpid Moles — Supplementary Materials

This repository contains supplementary data and code for the paper "Unraveling hidden species diversity of talpid moles using phylogenomics and skull-based deep learning." It includes phylogenomic data (UCE loci alignments) and morphometric analyses of talpid mole skulls (*Parascaptor*, *Euroscaptor*) using both geometric and measurement-based approaches.

## Overview

- **Phylogenomic data**: Alignments of 2989 UCE loci across 66 species for phylogenetic reconstruction.
- **Geometric morphometrics**: Ventral cranium outline analyses using two approaches:
  - **Elliptical Fourier Analysis (EFA)**: Outline-based shape quantification
  - **Semilandmark-based analysis**: Procrustes-aligned coordinate analysis
  - Both methods include PCA and CVA code, but **only PCA results were used in the paper**.
- **Measurement-based morphometrics**: Craniomandibular measurements with log10 transformation, PCA, and CVA analyses. **Only PCA results were used in the paper**.

## Directory Structure

### `alignments_data/`
Phylogenomic data for the study:
- `2989_genes_66_taxon.zip`: Alignments of 2989 UCE (Ultra-Conserved Element) loci across 66 species.

### `geometric_morphometrics/`
Ventral skull outline-based morphometric analyses:
- `morphometric_analysis.Rmd`: Complete R Markdown workflow containing:
  - Outline extraction from skull images
  - **Elliptical Fourier Analysis (EFA)** with PCA and CVA
  - **Semilandmark-based Generalized Procrustes Analysis (GPA)** with PCA and CVA
  - Convex hull visualization for species clustering
- `Parascaptor_V_JPG/`, `Euroscaptor_V_JPG/`: Raw ventral skull images (one per specimen).
- `Parascaptor_V_JPG_OUT/`, `Euroscaptor_V_JPG_OUT/`: Processed single-specimen outline outputs.
- `R_Data/`: Pre-saved R workspaces for fast reproduction:
  - `Parascaptor_skull_ventral.RData`
  - `Euroscaptor_skull_ventral.RData`

### `measurement-based_morphometrics/`
Craniomandibular measurement-based analyses:
- `Parascaptor.R`, `Euroscaptor.R`: Analysis scripts including:
  - Data import from Excel files
  - PCA on log10-transformed measurements
  - CVA using Linear Discriminant Analysis (LDA)
  - Convex hull visualization
- `Parascaptor_1023.xlsx`, `Euroscaptor_1023.xlsx`: Raw craniomandibular measurement tables.
- `Parascaptor_log10.xlsx`, `Euroscaptor_log10.xlsx`: Log10-transformed measurement data.

## Usage and Workflow

### Geometric Morphometrics

#### Quick Start (Pre-computed Results)
Load `.RData` files from `geometric_morphometrics/R_Data/` in R:
```r
load("geometric_morphometrics/R_Data/Parascaptor_skull_ventral.RData")
load("geometric_morphometrics/R_Data/Euroscaptor_skull_ventral.RData")
```

#### Full Pipeline
Open and run `geometric_morphometrics/morphometric_analysis.Rmd` in RStudio. The workflow includes:

**Method 1: Elliptical Fourier Analysis (EFA)**
- Extracts outlines from ventral skull images using `outlineR`
- Performs EFA using `Momocs` package
- Conducts PCA on Fourier coefficients
- Conducts CVA for species discrimination

**Method 2: Semilandmark-based Analysis**
- Samples outline points as semilandmarks
- Performs Generalized Procrustes Analysis (GPA) using `fgProcrustes()`
- Conducts PCA on Procrustes-aligned coordinates
- Conducts CVA for species discrimination

**Required R packages:**
```r
install.packages(c("outlineR", "Momocs", "geomorph", "ggplot2", "dplyr",
                   "patchwork", "ggfortify", "Morpho", "shapes",
                   "tibble", "plotly"))
```

### Measurement-Based Morphometrics
Run the analysis scripts:
```r
source("measurement-based_morphometrics/Parascaptor.R")
source("measurement-based_morphometrics/Euroscaptor.R")
```

These scripts perform:
- Import log10-transformed craniomandibular measurements from Excel files
- PCA with scaling (standardization) using `prcomp()`
- CVA using Linear Discriminant Analysis (`lda()` from MASS package)
- Convex hull visualization for species group comparisons
- Export plots as PDF files

**Required R packages:**
```r
install.packages(c("dplyr", "ggplot2", "readxl", "Morpho", "MASS", "tidyr"))
```

## Data Format

### Image File Naming
Skull images follow: `Genus#species#specimenID#source#s#v.jpg`
- `#s#v`: Indicates ventral skull view.

### Measurement Tables
- Excel format (`.xlsx`) with craniomandibular measurements (columns 2-16).
- First column contains species names.
- Both raw and log10-transformed data are provided.

## Important Notes

- **Paper results**: Only PCA results from both geometric and measurement-based morphometrics were used in the paper. CVA code is included for reference but those results were not presented in the publication.
- **Two geometric methods**: The `morphometric_analysis.Rmd` contains both EFA-based and semilandmark-based approaches for comparison.

## System Requirements
- **R** >= 4.2
- **RStudio** (recommended for `.Rmd` files)

## License
See the `LICENSE` file for terms of use.
