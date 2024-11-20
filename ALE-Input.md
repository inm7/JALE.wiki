ALE
This wiki page will guide you through the process of setting up and running an ALE meta-analysis.

First we need to set up two excel files that will serve as input for all following steps:

1. Experiment information
Please use the following format / syntax:

The spreadsheet should have a title row that will not be read
The order of the columns should be as in this example
Tags are optional
At the moment numeric tags are not working!

![image](https://github.com/user-attachments/assets/a625c17b-e0c7-43e1-97f0-e9ed76c3466d)

Important note: In either case the tags are taken straight as they are, so please make sure that spelling (including spaces etc) is consistent throughout the file!

2. Analysis information
Please use the following format / syntax:

![image](https://github.com/user-attachments/assets/c1c81ee1-bcf9-4080-a4d7-0f8300d7a707)

1st column:

M denotes main effect
P denotes probabilistic / subsampled / CV'd ALE
Need to specify the desired N after the P, e.g. P17
C denotes contrast (this line and the following are contrasted against each other). If the respective main effects in the two lines [e.g. 3 and 4] are not yet computed, they will be evaluated
B denotes balanced contrast. This way both analysis will be based on the same N. (Option to specify the desired N after the B, e.g. B17)
Option to specify the desired N after the B, e.g. B17. If no N is provided N will be equal to the smaller analysis N - 2 or the mean between the smaller analysis N and 17 depending on which is smaller.
2nd column: Titel of the effect. Ideally avoid spaces and non file-name characters. When (re-) entering a title as part of a contrast, please keep naming/spelling consistent otherwise the “old” main effect is not recognized

3rd column onwards: Specify the analysis by tags.

+ALL -> Include the entire set of experiments in that matfile
+Tag -> Include only those experiments that have the respective label
+Tag1 +Tag2 -> Conjunction, includes only experiments that have both labels
+Tag1 +Tag2 ? -> Logical ‘OR’, includes experiments that have either label
-Tag -> Exclude experiments that have the respective label
$VOI -> additionally to the voxel-wise analysis perform VOI analysis for the specified VOI [full path/filename, binary mask]. Multiple VOIs can be entered after each other and are evaluated at the same time. Furthermore an atlas can be added and a ROI analysis will be run for each distinct region specified in the atlas



