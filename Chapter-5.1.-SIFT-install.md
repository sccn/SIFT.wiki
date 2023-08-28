It is assumed that you have **Matlab® 2008a** or later, the Signal
Processing Toolbox, Statistics Toolbox,
[EEGLAB](http://sccn.ucsd.edu/eeglab/) and the
[SIFT](http://sccn.ucsd.edu/wiki/SIFT#SIFT_Downloads) toolbox. SIFT should work with all versions of EEGLAB (10 and later). This version of the tutorial was tested with EEGLAB 2023.1.

To **get started**, follow these steps:

1\) Start MATLAB

2\) [Download EEGLAB](https://sccn.ucsd.edu/eeglab/download.php). Add EEGLAB root folder to the path (**File -\> Set Path; Add
Folder**)

3\) Type `eeglab` at the command prompt

4\) Use EEGLAB menu item "Manage extension," select SIFT, and install it

5\) Optional: if you want to use the ARfit
model-fitting algorithm. \[NOTE: You must manually install
as follows: Download the free ARfit package from
<https://climate-dynamics.org/software/#arfit>. After downloading and
unzipping the ARfit package, place the **`/arfit/`** folder in
**<SIFT-path>`/external/`** where **<SIFT-path>** is the full path to
the SIFT root directory\]

6\) Once the EEGLAB main GUI is visible, you are good to go! You will
find SIFT under the EEGLAB menu: **Tools-\>SIFT**. SIFT will
automatically be made accessible whenever you start EEGLAB.

If you wish to use SIFT from the command-line (no EEGLAB GUI submenu)
make sure that EEGLAB is added to your path (with subfolders), and
execute the StartSIFT.m script located in the SIFT root directory. Note
that, in this case, SIFT need not be located in the /plugins
subdirectory of EEGLAB.
