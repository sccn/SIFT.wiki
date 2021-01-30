In section 3. we stated that data stationarity is a necessary
precondition for accurate VAR estimation. However, it is well-known that
neural data, including EEG and Local Field Potentials (LFPs), can be
highly non-stationary, exhibiting large fluctuations in both the mean
and variance over time. For instance, a record of EEG data containing
evoked potentials (EPs) is a classic example of a non-stationary time
series (both the mean and variance of the series changes dramatically
and transiently during the evoked response). Another example would be
EEG data collected during slow-wave sleep, which exhibits slow
fluctuations in the mean EEG voltage over time. A number of algorithms
have been proposed for fitting VAR models to non-stationary series. In
the neuroscience community the most popular approaches include
segmentation (overlapping sliding-window) approaches (Jansen et al.,
1981; Florian and Pfurtscheller, 1995; Ding et al., 2000), state-space
(Kalman filtering) approaches (Schlögl, 2000; Sommerlade et al., 2009),
and non-parametric methods based on minimum-phase spectral matrix
factorization (Dhamala et al., 2008). All of these approaches are
currently – or soon to be made – accessible in SIFT. Here we will
briefly outline the concepts behind each modeling approach.



3.4.1. Segmentation-based Adaptive VAR (AMVAR) models
-----------------------------------------------------

A segmentation-based AMVAR adopts an approach rather similar to the
concept behind short-time fourier transforms or other windowing
techniques. Namely, we extract a sliding window of length *W* from the
multivariate dataset, and fit our VAR\[*p*\] model to this data. We then
increment the window by a (small) quantity *Q* and repeat the procedure
until the start of the window is greater than *T-W*. This produces
*floor((T-W)/Q+1)* VAR coefficient matrices which describe the evolution
of the VAR\[*p*\] across time. The concept here is that by using a
sufficiently small window, the data will be *locally stationary* within
the window and suitable for VAR modeling. By using highly overlapping
windows (small *Q*) we can obtain coefficients that change relatively
smoothly with time. Figure 1 shows a schematic of the sliding-window
AMVAR approach.


One concern here is whether sufficient data points are available to
<img src="https://latex.codecogs.com/svg.latex?{ {M}^{2}}{p}">minimum of *<img src="https://latex.codecogs.com/svg.latex?{ {M}^{2} }{p}">* data samples. However, in practice,we would like to have at least 10 times as many data points as free
parameters (Schlögl and Supp, 2006; Korzeniewska et al., 2008). When
multiple realizations (e.g., experimental trials) are available, we can
assume that each trial is a random sample from the same stochastic
process and average covariance matrices across trials to reduce the bias
of our model coefficient estimator (Ding et al., 2000). For the LS
algorithm, explained in section 3. , this yields the modified estimator:


<img src="https://latex.codecogs.com/svg.latex?\hat{B}=E({ {X}^{(i)} }{ {{Z}'}^{(i)} })E{ {({ {Z}^{(i)} }{{{Z}'}^{(i)} })}^{-1} }">

Where *<img src="https://latex.codecogs.com/svg.latex?{ {x}^{(i)} }">* and *<img src="https://latex.codecogs.com/svg.latex?{ {x}^{(i)} }">* denotematrices *X* and *Z* for the <img src="https://latex.codecogs.com/svg.latex?{i}^{th}"> single-trial and theexpected value is taken across all trials. This approach effectively
increases the number of samples available for a sliding window of length
*W* from *W* to *WN*, where *N* is the number of trials/realizations.
This allows us to potentially use very small windows (containing as few
as *p+1* sample points) while still obtaining a good model fit.


When using short windows with multi-trial data, an important
preprocessing step is to pointwise subtract the ensemble mean and divide
by the ensemble standard deviation (ensemble normalization). This
ensures that the ensemble mean is zero and the variance is one, at every
time point. This can dramatically improve the local stationarity of the
data (Ding et al., 2000). An important result of this is that we are
essentially modeling dependencies in the residual time-series after
removing the event-related potential (ERP) from the data. The fact that
this preprocessing step has become common practice in published
applications of AMVAR analysis to neural data suggests that there is, in
fact, rich task-relevant information present in the so-called “residual
noise” component of the EEG which cannot be inferred from the ERP itself
(Ding et al., 2000; Bressler and Seth, 2010). This fits under the model
that mean-field electrophysiological measures such as LFPs and EEG
measure a sum of (potentially oscillatory) ongoing activity and evoked
responses where the amplitude and phase of the evoked response depends
largely on the phase of the ongoing oscillations (Kenet et al., 2005;
Wang et al., 2008). Analyzing the phase structure of the stationary
ongoing oscillations may provide a deeper insight into the state of the
underlying neural system than the analysis of the evoked responses
themselves.


![Image:images/SIFTfig1.jpg](images/SIFTfig1.jpg )


<font color=royalblue>Figure 1. Schematic of sliding-window AMVAR
modeling. W is the window length, T is the length of each trial in
samples, N is the number of trials. </font>
