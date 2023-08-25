Now let’s load our sample datasets in EEGLAB. We will first load the
*RespWrong.set* file and then *RespCorr.set* located in the
**<SIFT-path>`/Data/`** folder.



![Image:images/SIFTfig5.jpg](images/SIFTfig5.jpg )

*Figure caption. Load RespWrong.set then RespCorr.set*

Now select both datasets from the **Datasets > Select multiple datasets** menu. This will enable SIFT to process these
datasets in sequence, and visualize differences in connectivity between
conditions.



![Image:images/SIFTfig6.jpg](images/SIFTfig6.jpg )

*Figure caption. Select both datasets in EEGLAB*


Note that the “ICA weights” field in the dataset description is set to
“Yes” indicating we have ICA decompositions for both these datasets.
Source separation (and localization for advanced visualization) is
currently a prerequisite for the GUI-based SIFT data-processing
pipeline, although it is possible to apply low-level SIFT command-line
routines to analyze connectivity using channel data. Future releases of
SIFT will support a wider variety of data formats.

It is now necessary to select which components to process. To do so, use 
EEGLAB  **Tools > Remove components from data**

