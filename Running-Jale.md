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

### **Base Folder: `<base_path>`**
The root directory where the folder structure is created. You specify this path when calling the `folder_setup` function.

---

### **Subfolders in `Results/`**

#### **`Results/MainEffect/`**
- **`Full/`**:
  - `Volumes/`: Stores volume-related data for the MainEffect analysis.
  - `Foci/`: Contains data related to foci used in the analysis.
  - `Contribution/`: Holds contribution files for MainEffect results.
  - `NullDistributions/`: Stores null distributions for statistical validation.
- **`CV/`**:
  - `Volumes/`: Stores cross-validation volume data.
  - `NullDistributions/`: Contains null distributions for the cross-validation analysis.
- **`ROI/`**:
  - This folder stores region-of-interest-specific data for MainEffect analysis.

#### **`Results/Contrast/`**
- **`Full/`**:
  - `NullDistributions/`: Stores null distributions for the full contrast analysis.
  - `Conjunctions/`: Contains conjunction-related data for the full contrast analysis.
- **`Balanced/`**:
  - `NullDistributions/`: Stores null distributions for the balanced contrast analysis.
  - `Conjunctions/`: Contains conjunction-related data for the balanced contrast analysis.

- logs folder
  