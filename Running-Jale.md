# Running Jale

After installing JALE you can run an ALE directly from your command line using the following command:

```bash
python -m jale /path/to/your/yaml/file.yml
```

When running this command for the first time in a new virtual python environment it can take a minute or two till you see your first output.
If everything is working correctly your output should look something like this:

<img width="674" alt="image" src="https://github.com/user-attachments/assets/ac0f9f0b-12d3-4cbe-91bc-28649286fb5f">

# Output

JALE will create two new folders in your project folder:

## Results folder

This folder will contain all relevant resulting files from your ALE analyses

```
<base_path>/
├── Results/
│   ├── MainEffect/
│   │   ├── Full/
│   │   │   ├── Volumes/
│   │   │   ├── Foci/
│   │   │   ├── Contribution/
│   │   │   └── NullDistributions/
│   │   ├── CV/
│   │   │   ├── Volumes/
│   │   │   └── NullDistributions/
│   │   └── ROI/
│   ├── Contrast/
│   │   ├── Full/
│   │   │   ├── NullDistributions/
│   │   │   └── Conjunctions/
│   │   └── Balanced/
│   │       ├── NullDistributions/
│   │       └── Conjunctions/
│   └── MA_Clustering/
├── logs/
```

---

## **Folder Details**

#### **`Results/MainEffect/`**
- **`Full/`**:
  - `Volumes/`: Stores thresholded and unthresholded Nifti-Files for all relevant statistics (ALE, Z, TFCE).
  - `Foci/`: Contains Nifti-Files showing all included Foci.
  - `Contribution/`: Holds contribution files for MainEffect results. These contribution files allow for detailed analysis of significant clusters of convergence. Please see the [Contribution](Contribution) wiki page for more information on the structure of this file.
  - `NullDistributions/`: Stores null distributions computed by non-linear histogram integration and monte-carlo simulation. These are not human readable and only used to allow for quicker recomputation of an effect.
- **`CV/`**:
  - `Volumes/`: Stores the averaged ALE maps for each probabilistic ALE analyses.
  - `NullDistributions/`: Contains null distributions for the probabilistc ALE. These are not human readable and only used to allow for quicker recomputation of an effect.
- **`ROI/`**:
  - This folder stores output for ROI ALE analysis.

#### **`Results/Contrast/`**
- **`Full/`**:
  - `NullDistributions/`: Stores null distributions for the full contrast analysis.
  - `Conjunctions/`: Contains conjunction-related data for the full contrast analysis.
- **`Balanced/`**:
  - `NullDistributions/`: Stores null distributions for the balanced contrast analysis.
  - `Conjunctions/`: Contains conjunction-related data for the balanced contrast analysis.


# Logs folder
  