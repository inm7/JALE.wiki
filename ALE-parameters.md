# Configuration Parameters for ALE

This page provides a detailed explanation of the parameters available in the `config.yml` file. These settings control various aspects of the ALE analysis workflow. **Please note:** There are clear recommendation on the parameter settings (see: Eickhoff et al., 2012; Eickhoff et al. 2016; Frahm et al., 2022; Frahm et al., 2024). 

---

## Project Folder

The **Project Folder** section specifies the file paths for key project documents:

- **`analysis_info`**  
  - **Example:** `"analysis_info.xlsx"`  
  - **Description:** Excel file containing analysis-related information.

- **`experiment_info`**  
  - **Example:** `"experiment_info.xlsx"`  
  - **Description:** Excel file containing details about the experiments.

---

## ALE Parameters

These parameters control the main ALE analysis settings:

- **`pool_experiments`**  
  - **Recommendation:** `False`  
  - **Description:** When enabled, multiple experiments from the same paper are pooled into a single experiment. This helps in cases where individual experiments are not statistically independent. Please note, pooling only makes sense when doing an analysis across all experiments. For example, in a meta-analysis on emotion processing, a study can contribute multiple experiments by reporting coordinates for positive but also negative stimuli. In case you have coded the valence in your experiment_info file and run an analysis across all experiments including positive and negative stimuli, studies reporting coordinates of both positive and negative stimuli will be treated as two experiments although they come from the same participant group. Here, enabling pooling_experiments would be useful. However, if two separate analyses with one for positive and another for negative stimuli should be calculated, enabling pooling should not be done.

Please be aware that two rows of the experiment_info file are only treated as the same experiment, when all column values of the two rows are identical. Thus, it is often helpful to only include columns in your experiment_info file,  which are relevant for the analysis. For example, when running two analyses for positive and negative stimuli, only keep the columns of  "Article", "Subjects", "x", "y", "z", "space" and the column that codes the "valence" in the file and remove potential other tags (for example an additional column with information on the specific type of valence, i.e. angry, fearful) that could lead to separation of studies into different experiments.

Often it is therefore necessary to calculate different analyses by using different experiment_info and analysis files.

- **`tfce_enabled`**   
  - **Description:** Enables TFCE (Threshold-Free Cluster Enhancement) for multiple comparison correction (for main effects). (See Frahm et al., 2022 for details.)

- **`gm_masking`**  
  - **Recommendation:** `True`  
  - **Description:** If enabled, the ALE map and all subsequent maps will be masked by the ICBM 10% GM mask to restrict the analysis to gray matter regions.

- **`bin_steps`**  
  - **Recommended:** `0.0001`  
  - **Description:** Defines the size of the bins used in the Modeled Activation (MA) histogram. Smaller steps provide a finer resolution of the histogram.

- **`cutoff_predict_enabled`**  
  - **Recommended:** `True`  
  - **Description:** When enabled, xgboost models are used for main-effect analysis to predict cutoff values instead of relying on monte carlo simulation. (Refer to Frahm et al., 2024.). Importantly, if characteristics of your dataset doesn't correspond to those of the datasets on which the models where trained on (when your dataset is larger than 150 experiments and/or at least one of the experiments includes a sample size larger than 300 and/or at least one of the experiments involves more than 150 foci), please always veryify your results by analyses that use the traditional permutation procedure (i.e. disabling cutoff_predict)

- **`significance_threshold`**  
  - **Recommended:** `0.05`  
  - **Description:** The p-value required for significance. **Important:** For main effect analysis, this setting only applies if `cutoff_predict_enabled` is disabled.

- **`cluster_forming_threshold`**  
  - **Recommended:** `0.001`  
  - **Description:** Sets the preliminary cluster forming threshold for cluster-level family-wise error correction of the main effects. **Important:** This is only effective if `cutoff_predict_enabled` is disabled.

- **`monte_carlo_iterations`**  
  - **Recommended:** `5000`  
  - **Description:** Number of iterations used for monte-carlo based multiple comparison correction, PALE and balanced contrast analysis. **Note:** For main effects, only applicable when `cutoff_predict_enabled` is disabled.

- **`subsample_n`**  
  - **Recommended:** `2500`  
  - **Description:** The number of subsamples calculated for the probabilistic ALE algorithm.

- **`contrast_permutations`**  
  - **Recommended:** `10000`  
  - **Description:** Specifies the number of iterations used in the classic contrast algorithm.

- **`contrast_correction_method`**   
  - **Options:** `"cFWE"`, `"vFWE"`, `"tfce"`  
  - **Description:** Determines the correction method of the main effect used for masking the contrast-analysis.  
    - `"cFWE"`: Cluster-level family-wise error correction  
    - `"vFWE"`: Voxel-level family-wise error correction  
    - `"tfce"`: Threshold-Free Cluster Enhancement correction

- **`difference_iterations`**  
  - **Recommended:** `1000`  
  - **Description:** Number of sub-iterations used in the balanced contrast algorithm.

- **`nprocesses`**   
  - **Description:** Sets the number of parallel processes for various steps in the ALE algorithm. Adjust this number based on the capabilities of your machine.

---

## MA_Clustering Parameters

These parameters control the settings for the Modeled Activation (MA) clustering process. 

- **`max_clusters`**   
  - **Description:** The maximum number of clusters allowed in the analysis.

- **`subsample_fraction`**  
  - **Recommended:** `0.9`  
  - **Description:** The fraction of data used in each subsampling iteration during the clustering process.

- **`sampling_iterations`**  
  - **Recommended:** `1000`  
  - **Description:** Number of iterations for subsampling in the clustering algorithm.

- **`null_iterations`**  
  - **Recommended:** `5000`  
  - **Description:** Number of iterations used to generate the null distribution for SI and CH values for statistical testing.

- **`correlation_type`**  
  - **Options:** `"spearman"`, `"pearson"`  
  - **Description:** Specifies the type of correlation coefficient used to assess similarity between clusters.

- **`clustering_method`**    
  - **Options:** `"hierarchical"`, `"kmedoids"`  
  - **Description:** Determines the clustering method.

- **`linkage_method`**    
  - **Options:** `"complete"`, `"average"`  
  - **Description:** Defines the linkage method for hierarchical clustering.

---

## Important Notes

- **Modifying Parameters:** Changes to the `config.yml` file can significantly affect the outcome of your analyses. Only adjust these parameters if you fully understand their implications.
- **Further Reading:** For more detailed explanations and the latest updates, please refer to the ALE documentation and the cited publications (e.g., Frahm et al., 2022; Frahm et al., 2024).