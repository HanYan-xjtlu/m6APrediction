# m6APrediction: Machine Learning-Based Prediction of m6A RNA Modification Sites

## Overview

m6APrediction is an R package designed to predict N6-methyladenosine (m6A) RNA modification sites using a trained Random Forest model.  
The package provides:

- A utility function for encoding DNA 5-mer sequences (`dna_encoding()`)
- A prediction function for multiple RNA samples (`prediction_multiple()`)
- A prediction function for a single RNA sample (`prediction_single()`)


## Installation

Before installing the package, make sure the required dependency is installed:

```r
install.packages("randomForest")
install.packages("devtools")  # if not installed

devtools::install_github("HanYan-xjtlu/m6APrediction")

```

## Example Usage

Below is a minimal, complete example demonstrating the usage of all exported functions in the m6APrediction package.

```r
library(m6APrediction)

# 1. Encode DNA 5-mers into a feature matrix
dna_encoding(c("ATCGA", "TGCAT"))

# 2. Predict m6A sites for multiple RNA samples
# Load trained random forest model and example dataset
mdl <- readRDS(system.file("extdata", "rf_fit.rds", package = "m6APrediction"))
df  <- read.csv(system.file("extdata", "m6A_input_example.csv", package = "m6APrediction"))

# Run prediction on multiple samples
prediction_multiple(mdl, df, positive_threshold = 0.6)

# 3. Predict m6A site for a single RNA input
prediction_single(
  ml_fit = mdl,
  gc_content = 0.6,
  RNA_type = "mRNA",
  RNA_region = "CDS",
  exon_length = 12,
  distance_to_junction = 5,
  evolutionary_conservation = 0.8,
  DNA_5mer = "ATCGT",
  positive_threshold = 0.5
)
```

## Model Performance
The ROC and PRC curves generated during Practical 4 demonstrate the strong performance of the Random Forest model used in this package.

### ROC Curve
![ROC Curve](images/roc_curve.png)
ROC aucs = 0.8860410

### Precision–Recall Curve
![PRC Curve](images/prc_curve.png)
PRC aucs = 0.7036536
