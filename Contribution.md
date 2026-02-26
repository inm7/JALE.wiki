# Contribution File Structure

The `contribution` function generates a `.txt` file for each thresholding technique (vFWE, cFWE, TFCE) containing detailed information about the contribution of individual experiments and tasks to significant clusters identified in the meta-analysis. Below is the detailed structure of the output:

---

## **1. Header Section**

The file begins with a header summarizing the meta-analysis or experiment details:

- **Experiment Name**: The name of the experiment (`exp_name`).
- **Experiment Summary**:
  - The total number of experiments analyzed.
  - The total number of unique subjects across all experiments.
  - The average number of subjects per experiment.

### Example:
```
Starting with MetaAnalysis1!

MetaAnalysis1: 10 experiments; 500 unique subjects (average of 50.0 per experiment)
```

---

## **2. Correction Method-Specific Results**

### **a. Cluster Summary**
- A list of significant clusters detected in the meta-analysis for the given correction method.
- Each cluster includes:
  - **Cluster Index**: The numerical index of the cluster.
  - **Number of Voxels**: Total voxels in the cluster.
  - **Cluster Center Coordinates**: The center of the cluster in MNI space (x/y/z).

### Example:
```
Cluster 1: 25 voxels [Center: -10/20/30]
```

### **b. Experiment Contributions**
Here all experiments are listed that contribute to the respective cluster, determined by a change of the ALE value in that cluster, when the experiment is removed from the analysis.
- For each experiment contributing significantly to the cluster, the following is reported:
  - **Article Name**: The publication or study name.
  - **Metrics**:
    - **Sum of Activations (SUM)**: Sum of the ALE values across all voxels of the respective cluster for the respective experiment.
    - **Average voxel-wise Contribution (AVG)**: Average ALE contribution per voxel in the cluster for the respective experiment.
    - **Proportional Contribution (NORM)**: Overall average contribution of the respective experiment to the ALE value, computed from the
      ratio of ALE-values at the location of the cluster with and without the experiment in question. A low value indicates that removing this
      experiment has litte impact on the ALE value, a high number indicates that the score is driven by that experiment.
    - **Max Contribution (MAX)**: Maximum contribution to the cluster activation, normalized. This indicates how much the respective
      experiment contributed to the voxel it contributed most.
  - **Number of Subjects (SUBJ)**: Total subjects in the experiment.

### Example:
```
Study1        0.123   12.3   25.00   50.00   (40)
Study2        0.095   10.5   20.00   45.00   (35)
```

### **c. Tag Contributions**
- For each tag contributing to the cluster:
  - **Tag Name**: Name of the tag.
  - **Metrics**:
    - **Sum of Activations (SUM)**: Total ALE value across all voxels of the cluster for the respective tag.
    - **Average voxel-wise Contribution (AVG)**: Average ALE contribution per voxel in the cluster for the respective tag.
    - **Proportional Contribution (NORM)**: Overall percentage-wise contribution of the respective tag, normalized.

### Example:
```
Task Contributions:
Tag1          0.250   15.5   30.00
Tag2          0.150   10.0   25.00
```

---

## **3. No Significant Results**

If no significant clusters are found for a correction method, the file includes the following message:
```
No significant clusters in TFCE!
```

---

## **Output File Example**

Below is a complete example of what the output file might look like:

```
Starting with MetaAnalysis1!

MetaAnalysis1: 10 experiments; 500 unique subjects (average of 50.0 per experiment)

Cluster 1: 25 voxels [Center: -10/20/30]

Study1        0.123   12.3   25.00   50.00   (40)
Study2        0.095   10.5   20.00   45.00   (35)

Task Contributions:
Task1          0.250   15.5   30.00
Task2          0.150   10.0   25.00


Cluster 2: 15 voxels [Center: -15/25/35]

Study3        0.105   11.0   22.00   40.00   (30)
Study4        0.080    8.5   18.00   35.00   (25)

Task Contributions:
Task3          0.200   12.5   28.00
Task4          0.100    9.0   24.00
```

---

## **Key Points**

- The output file is organized to provide detailed information for each correction method and its corresponding significant clusters.
- Contributions are broken down into experiments and tasks to analyze their individual impacts.
- If no clusters are detected for a correction method, a note is included to reflect that.

This structure ensures that users can easily interpret which experiments and tasks contribute to specific clusters in a meta-analysis.