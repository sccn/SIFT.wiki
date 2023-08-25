Now let’s load our sample datasets in EEGLAB. We will first load the
*RespWrong.set* file and then *RespCorr.set* located in the
**<SIFT-path>`/Data/`** folder.



![Image:images/SIFTfig5.jpg](images/SIFTfig5.jpg )

<font color=royalblue> Figure caption. Load RespWrong.set then RespCorr.set
</font>


Now select both datasets from the **Datasets <img src="https://latex.codecogs.com/svg.latex?\to "> Select multiple datasets** menu. This will enable SIFT to process these
datasets in sequence, and visualize differences in connectivity between
conditions.



![Image:images/SIFTfig6.jpg](images/SIFTfig6.jpg )

<font color=royalblue> Figure caption. Select both datasets in EEGLAB </font>


Note that the “ICA weights” field in the dataset description is set to
“Yes” indicating we have ICA decompositions for both these datasets.
Source separation (and localization, for advanced visualization) is
currently a prerequisite for the GUI-based SIFT data-processing
pipeline, although it is possible to apply low-level SIFT command-line
routines to analyze connectivity using channel data. Future releases of
SIFT will support a wider variety of data formats.
