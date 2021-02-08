![700px\|link=](images/SIFT_splashslide.jpg )




==


Welcome to the repository for the Source Information Flow Toolbox (SIFT)


==

<table>
<tbody>
<tr class="odd">
<td><p>Developed and Maintained by: Tim Mullen (SCCN, INC, UCSD)<br />
Web: <a href="http://www.antillipsi.net">http://www.antillipsi.net</a><br />
Email: &lt;Tim's first name&gt; (at) sccn (dot) ucsd (dot) edu</p></td>
</tr>
</tbody>
</table>

SIFT is an EEGLAB-compatible toolbox for analysis and visualization of
multivariate causality and information flow between sources of
electrophysiological (EEG/ECoG/MEG) activity. It consists of a suite of
command-line functions with an integrated Graphical User Interface for
easy access to multiple features. There are currently six modules: data
preprocessing, model fitting and connectivity estimation, statistical
analysis, visualization, group analysis, and neuronal data simulation.

Methods currently implemented include:

-   Preprocessing routines
-   Time-varying (adaptive) multivariate autoregessive modeling
    -   granger causality
    -   directed transfer function (DTF, dDTF)
    -   partial directed coherence (PDC, GPDC, PDCF, RPDC)
    -   multiple and partial coherence
    -   event-related spectral perturbation (ERSP)
    -   and many other measures...
-   Bootstrap/resampling and analytical statistics
    -   single-condition (test for absence of information flow)
    -   between-condition (test for condition A = condition B)
    -   event-related (difference from baseline))
-   A suite of programs for interactive visualization of information
    flow dynamics across time and frequency (with optional 3D
    visualization in MRI-coregistered source-space).

### SIFT Downloads

SIFT releases can be downloaded below. **For installation and startup
instructions please refer to [Chapter 6.1 of the SIFT
Manual](http://sccn.ucsd.edu/wiki/Chapter_6.1._System_Requirements).**

|                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------|
| **TIP:** You can also install SIFT using the [EEGLAB Extension Manager](https://sccn.ucsd.edu/wiki/EEGLAB_Extensions). |

|                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Compatibility Warning:** If you are using Matlab R2013a or later, please use SIFT 0.9.8-alpha or a later version. Please note that SIFT has only been tested with Matlab R2009a through R2013b. Some features of the software may not be compatible with earlier/later versions of Matlab. |

Please note that the SIFT datastructures created using alpha versions of
SIFT (release 0.9.8-alpha or earlier) are not fully compatible with
release 1.0-beta (or later) versions of SIFT.

You may use the function
[hlp_upgradeAlphaToBeta()](http://bit.ly/1823hWx) (included with SIFT
beta release 1.33) to upgrade datasets created in SIFT 0.9.8-alpha or
earlier to beta-compatible versions. <span style="color:red">No data
will be deleted in this conversion.</span>

<table>
<tbody>
<tr class="odd">
<td><p><a href="Dl_ico.png" title=>link=</a></p></td>
<td><p><a href="https://www.nitrc.org/frs/downloadlink.php/9395">SIFT Latest Build (unstable)</a></p>
<p><a href="https://www.nitrc.org/frs/downloadlink.php/9394">SIFT 1.4.1</a> <span style="color:red">*NEW*</span></p>
<p><a href="https://www.nitrc.org/frs/downloadlink.php/6003">SIFT 1.3 Beta</a></p>
<p><a href="https://www.nitrc.org/frs/downloadlink.php/4235">SIFT 0.9.8-alpha</a></p></td>
</tr>
<tr class="even">
<td><p><a href="Dl_ico.png" title=>link=</a></p></td>
<td><p><a href="https://sccn.ucsd.edu/eeglab/download/SIFT_SampleData.zip">Sample data for the tutorial</a> (143 Mb)</p></td>
</tr>
<tr class="odd">
<td><p><a href="Dlpdf.jpeg" title=>50px|link=</a></p></td>
<td><p>70-page <a href="https://sccn.ucsd.edu/githubwiki/files/sift_manual_0.1a.pdf" title="wikilink">SIFT manual</a>. It gives both SIFT methods theory and a practical guide to using SIFT using downloadable sample data. <strong>An updated web version is also available <a href="http://sccn.ucsd.edu/wiki/SIFT#SIFT_Online_Handbook_and_User_Manual">below</a>.</strong> <span style="color:red">NOTE: </span> The practical guide applies to alpha releases of SIFT. <strong>A tutorial for version 1.0-beta or later is available <a href="https://sccn.ucsd.edu/githubwiki/files/_eeglab2013_sift_practicum.pdf" title="wikilink">here</a></strong></p></td>
</tr>
<tr class="even">
<td><p><a href="Dlpdf.jpeg" title=>50px|link=</a></p></td>
<td><p>Sample slides from the 15th International EEGLAB Workshop in Beijing, China (June 16, 2012): <a href="https://sccn.ucsd.edu/githubwiki/files/sift_lecture.pdf‎" title="wikilink">SIFT Lecture: Theory and Applications</a></p>
<p><a href="https://sccn.ucsd.edu/githubwiki/files/sift_practicum.pdf‎" title="wikilink">SIFT Lecture: Practicum</a>'''</p></td>
</tr>
</tbody>
</table>



### Citing SIFT

<table>
<tbody>
<tr class="odd">
<td><p>If you use SIFT for a paper or talk PLEASE don't forget to mention you used SIFT (provide the URL to this wiki) and include the following citation(s):<br />
Mullen, T. R. The dynamic brain: Modeling neural dynamics and interactions from human electrophysiological recordings (Order No. 3639187). 2014. Available from Dissertations &amp; Theses @ University of California; ProQuest Dissertations &amp; Theses A&amp;I. (1619637939)</p>
<p>Delorme, A., Mullen, T., Kothe, C., et al "EEGLAB, SIFT, NFT, BCILAB, and ERICA: New Tools for Advanced EEG Processing", <em>Computational Intelligence and Neuroscience</em>, vol. 2011, Article ID 130714, 12 pages, 2011 <a href="http://www.hindawi.com/journals/cin/2011/130714/">pdf</a><br />
<br />
And we'd be very happy to hear of any papers you have published using this toolbox :) fan/hate mail welcome at my email above.<br />
This is all very important for continuing maintenance and development of this software. Thanks very much!</p></td>
</tr>
</tbody>
</table>




SIFT Online Handbook and User Manual
====================================

A video-lecture on the (very) basic theory and application of SIFT to
modeling distributed brain dynamics in EEG is available
[here](http://sccn.ucsd.edu/eeglab/Online_EEGLAB_Workshop/EEGLAB12_info_flow.html)



<table>
<thead>
<tr class="header">
<th><p><span id="TOC"> Table of Contents </span></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><a href="https://github.com/sccn/SIFT/wiki/Chapter_2._Introduction" title="wikilink"><big><u><strong>2. Introduction</strong> </u></big></a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3._Multivariate_Autoregressive_Modeling" title="wikilink"><big><u> <strong>3. Multivariate Autoregressive Modeling</strong> </u></big></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.1._Stationarity_and_Stability" title="wikilink"><strong>3.1. Stationarity and Stability</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.2._The_Multivariate_Least-Squares_Estimator" title="wikilink"><strong>3.2. The Multivariate Least-Squares Estimator</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.3._Frequency-Domain_Representation" title="wikilink"><strong>3.3. Frequency-Domain Representation</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.4._Modeling_non-stationary_data_using_adaptive_VAR_models" title="wikilink"><strong>3.4. Modeling non-stationary data using adaptive VAR models</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.4._Modeling_non-stationary_data_using_adaptive_VAR_models#3.4.1._Segmentation-based_Adaptive_VAR_(AMVAR)_models" title="wikilink">3.4.1 Segmentation-based Adaptive VAR (AMVAR) models</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.5._Model_order_selection" title="wikilink"><strong>3.5. Model order selection</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation" title="wikilink"><strong>3.6. Model Validation</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.1._Checking_the_whiteness_of_the_residuals" title="wikilink">3.6.1. Checking the whiteness of the residuals</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.1.1._Autocorrelation_Function_(ACF)_Test" title="wikilink"><small> 3.6.1.1. Autocorrelation Function (ACF) Test </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.1.2._Portmanteau_Tests" title="wikilink"><small> 3.6.1.2. Portmanteau Tests </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.2._Checking_the_consistency_of_the_model" title="wikilink">3.6.2. Checking the consistency of the model</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.3._Checking_the_stability_and_stationarity_of_the_model" title="wikilink">3.6.3. Checking the stability and stationarity of the model</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_3.6._Model_Validation#3.6.4._Comparing_parametric_and_nonparametric_spectra_and_coherence" title="wikilink">3.6.4. Comparing parametric and nonparametric spectra and coherence</a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4._Granger_Causality_and_Extensions" title="wikilink"><big><u> <strong>4. Granger Causality and Extensions</u></big></strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4.1._Time-Domain_GC" title="wikilink"><strong>4.1. Time-Domain GC</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4.2._Frequency-Domain_GC" title="wikilink"><strong>4.2. Frequency-Domain GC</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4.3._A_partial_list_of_VAR-based_spectral,_coherence_and_GC_estimators" title="wikilink"><strong>4.3. A partial list of VAR-based spectral, coherence and GC estimators</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4.4._Time-Frequency_GC" title="wikilink"><strong>4.4. Time-Frequency GC</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_4.5._(Cross-)_correlation_does_not_imply_(Granger-)_causation" title="wikilink"><strong>4.5. (Cross-) correlation does not imply (Granger-) causation</strong></a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_5._Statistics" title="wikilink"><big><u> '''5. Statistics </u></big> '''</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_5.1._Asymptotic_analytic_statistics" title="wikilink"><em>' 5.1. Asymptotic analytic statistics</em>'</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_5.2._Nonparametric_surrogate_statistics" title="wikilink"><strong>5.2. Nonparametric surrogate statistics</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_5.2._Nonparametric_surrogate_statistics#5.2.1._Bootstrap_resampling" title="wikilink">5.2.1. Bootstrap resampling</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_5.2._Nonparametric_surrogate_statistics#5.2.2._Phase_Randomization" title="wikilink">5.2.2. Phase Randomization</a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6._Using_SIFT_to_analyze_neural_information_flow_dynamics" title="wikilink"><big><u> '''6. Using SIFT to analyze neural information flow dynamics </u></big> '''</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.1._System_Requirements" title="wikilink"><strong>6.1. System Requirements</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.2._Configuring_EEGLAB" title="wikilink"><strong>6.2. Configuring EEGLAB</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.3._Loading_the_data" title="wikilink"><strong>6.3. Loading the data</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.4._The_SIFT_analysis_pipeline" title="wikilink"><strong>6.4. The SIFT analysis pipeline</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing" title="wikilink"><strong>6.5. Preprocessing</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1._Theory:_preprocessing" title="wikilink">6.5.1. Theory: preprocessing</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.1._Component_Selection" title="wikilink"><small> 6.5.1.1. Component Selection </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.2._Epoching" title="wikilink"><small> 6.5.1.2. Epoching </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.3._Filtering" title="wikilink"><small> 6.5.1.3. Filtering </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.4._Downsampling" title="wikilink"><small> 6.5.1.4. Downsampling </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.5._Differencing" title="wikilink"><small> 6.5.1.5. Differencing </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.6._Detrending" title="wikilink"><small> 6.5.1.6. Detrending </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.5._Preprocessing#6.5.1.7._Normalization" title="wikilink"><small> 6.5.1.7. Normalization </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation" title="wikilink"><strong>6.6. Model Fitting and Validation</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.1._Theory:_selecting_a_window_length" title="wikilink">6.6.1. Theory: selecting a window length</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.1.1._Local_Stationarity" title="wikilink"><small> 6.6.1.1. Local Stationarity </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.1.2._Temporal_Smoothing" title="wikilink"><small> 6.6.1.2. Temporal Smoothing </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.1.3._Sufficient_amount_of_data" title="wikilink"><small> 6.6.1.3. Sufficient amount of data </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.1.4._Process_dynamics_and_neurophysiology" title="wikilink"><small> 6.6.1.4. Process dynamics and neurophysiology </small></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.2._Selecting_the_model_order" title="wikilink">6.6.2. Selecting the model order</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.3._Fitting_the_final_model" title="wikilink">6.6.3. Fitting the final model</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.6._Model_Fitting_and_Validation#6.6.4._Validating_the_fitted_model" title="wikilink">6.6.4. Validating the fitted model</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.7._Connectivity_Estimation" title="wikilink"><strong>6.7. Connectivity Estimation</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.8._Statistics" title="wikilink"><strong>6.8. Statistics</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.9._Visualization" title="wikilink"><strong>6.9. Visualization</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.9._Visualization#6.9.1._Interactive_Time-Frequency_Grid" title="wikilink">6.9.1. Interactive Time-Frequency Grid</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.9._Visualization#6.9.2._Interactive_Causal_BrainMovie3D" title="wikilink">6.9.2. Interactive Causal BrainMovie3D</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.9._Visualization#6.9.3._Causal_Projection" title="wikilink">6.9.3. Causal Projection</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.10._Group_Analysis" title="wikilink"><strong>6.10. Group Analysis</strong></a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.10._Group_Analysis#6.10.1._Disjoint_Clustering" title="wikilink">6.10.1. Disjoint Clustering</a><br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_6.10._Group_Analysis#6.10.2._Bayesian_Mixture_Model" title="wikilink">6.10.2. Bayesian Mixture Model</a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_7._Conclusions_and_Future_Work" title="wikilink"><big><u><strong>7. Conclusions and Future Work</strong></u></big></a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_8._Acknowledgements" title="wikilink"><big><u><strong>8. Acknowledgements</strong></u></big></a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_9._Appendix_I:_SIFT_0.1a_Function_Reference" title="wikilink"><big><u><strong>9. Appendix I: SIFT 0.1a Function Reference</strong></u></big></a><br />
<br />
<a href="https://github.com/sccn/SIFT/wiki/Chapter_10._References" title="wikilink"><big><u><strong>10. References</strong></u></big></a><br />
</p></td>
</tr>
</tbody>
</table>
