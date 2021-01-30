It is assumed that you have **Matlab® 2008a** or later, the Signal
Processing Toolbox, Statistics Toolbox,
[EEGLAB](http://sccn.ucsd.edu/eeglab/) and the
[SIFT](http://sccn.ucsd.edu/wiki/SIFT#SIFT_Downloads) toolbox.

To **get started**, follow these steps:

1\) Download the SIFT package and extract as a subfolder within the
`/plugins` subfolder of your EEGLAB repository.

2\) Start Matlab (2008a or later)

3\) Add EEGLAB root folder to the path (**File -\> Set Path; Add
Folder**)

4\) Type `eeglab` at command prompt

5\) You will receive a prompt asking if you'd like to download and
install the ARfit toolbox (optional, if you want to use the ARfit
model-fitting algorithm). If you consent, enter 'y' and check
command-line output for successful install.

\[NOTE: If ARfit installation is unsuccessful, you must manually install
as follows: Download the free ARfit package from
<http://www.gps.caltech.edu/~tapio/arfit/>. After downloading and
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
