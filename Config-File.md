# How to Create a YAML Configuration File for Your Project

This guide provides step-by-step instructions on how to create a YAML file for configuring your ALE analysis. YAML (YAML Ain't Markup Language) is a human-readable format commonly used for configuration files.

---

## Step 1: Open a Text Editor

You can use any text editor to create a YAML file. Popular options include:

- **Visual Studio Code**
- **Notepad++**
- **Sublime Text**
- **nano** or **vim** (for terminal users)

---

## Step 2: Save the File with a `.yaml` or `.yml` Extension

When you create the file, save it with an appropriate name, such as `config.yaml`. Ensure the file extension is `.yaml` or `.yml`.

---

## Step 3: Copy the YAML Template Below

Below is the YAML template for your project. Copy this content into your file:

```yaml
# Project Folder
project:
  analysis_info: "analysis_info.xlsx"
  experiment_info: "experiment_info.xlsx"


# ALE Parameters

parameters:
  
  # If enabled pools multiple experiments from same paper into one experiment; Recommended only for "ALL" analyses
  pool_experiments: False

  # If enabled TFCE is in addition to standard thresholding methods calculated (Frahm et al., 2022)
  tfce_enabled: True

  # If enabled ALE map (and therefore all following maps) will be masked by ICBM 10% GM mask; Recommended: True
  gm_masking: True

  # Size of bins used in MA histogram
  bin_steps: 0.0001 # Use and don't change: 0.0001
  
  # If enabled uses xgboost models to predict cutoffs instead of monte carlo simulation (Frahm et al., 2024); Recommended: True;
  # If datasetsize>150, Foci of at least one experiment >150 and sample size of at least one experiment >300 --> Please verify the results by calculating the analyses with the traditional permutation procedure
  cutoff_predict_enabled: True

  # P-value required for significance
  # !! ONLY IF CUTOFF PREDICT IS DISABLED, OTHERWISE WON'T HAVE EFFECT !!
  significance_threshold: 0.05 # Recommended: 0.05

  # Preliminary cluster forming threshold used in cluster-level family wise error correction
  # !! ONLY IF CUTOFF PREDICT IS DISABLED, OTHERWISE WON'T HAVE EFFECT !!
  cluster_forming_threshold: 0.001 # Recommended: 0.001

  # Iterations used for monte-carlo based multiple comparison correction 
  # !! ONLY IF CUTOFF PREDICT IS DISABLED, OTHERWISE WON'T HAVE EFFECT !!
  monte_carlo_iterations: 5000 # Recommended: 5000

  # N subsamples calculated for probabilistic ALE algorithm
  subsample_n: 2500 # Recommended: 2500 (for smaller datasets only the maximum of unique subsamples is used)

  # Iterations used in classic contrast algorithm
  contrast_permutations: 10000 # Recommended: 10000

  # Correction Method on which to base contrast algorithm
  contrast_correction_method: "cFWE"

  # Sub-Iterations used in balanced contrast algorithm
  difference_iterations: 1000 # Recommended: 1000

  # Number of parallel processes used for many different steps in the ALE algorith - maximum depends on your machine
  nprocesses: 2



# MA_Clustering Parameters
clustering_parameters:
  max_clusters: 10
  subsample_fraction: 0.9 # Recommended: 0.9
  sampling_iterations: 1000 # Recommended: 1000
  null_iterations: 5000 # Recommended: 5000
  correlation_type: "spearman" # Options: "spearman", "pearson"
  clustering_method: "hierarchical" # Options: "hierarchical", "kmedoids"
  linkage_method: "complete" # Options: "complete", "average"
  use_pooled_std: False 

```

## Step 4: Save the File

After pasting the content change the names of your experiment and analysis info file and, where necessary, the parameters relevant for your analysis. For example, when calculating a classic meta-analysis (main effect, contrasts), check and, where necessary, change the ALE parameters; when calculating a clustering analysis, change the clustering-parameters according to your needs. Then save the file with the name config.yaml. Importantly, each field must be specified (also ALE parameters when calculating clustering and vice versa), even when not used for the analysis.