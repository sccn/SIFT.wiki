When making inferences about information flow or causation in the neural
systems, it is highly important to also produce confidence intervals and
statistical significance thresholds for the estimator. The most common
statistical tests used in neural system identification are listed in
Table 5. Statistical routines in SIFT are designed to address one or
more of these three tests and currently fall under two main categories:
non-parametric surrogate statistics, and asymptotic analytic statistics.



<font color=royalblue>Table caption. Common statistical tests. Here C(i,j) is
the measured information flow from process *j* to process *i*.
C<sub>null</sub> is the expected measured information flow when there is
no true information flow, C<sub>base</sub> is the expected information
flow in some baseline period. </font>

|                              |                                                  |                                                                                                |                                    |
|------------------------------|--------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------|
| Test                         | Null Hypothesis                                  | What question are we addressing?                                                               | Applicable Methods                 |
| **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }">** | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }">**                          | Is there significantly non-zero information flow from process *j* <img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }"> *i* ?         | Phase randomization Analytic tests || **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{base} }">** | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{base} }">**       | Is there a difference in information flow relative to the baseline?                            | Bootstrap resampling               || **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{AB} }">**   | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{AB} }">** | Is there a difference in information flow between experimental conditions/populations A and B? | Bootstrap resampling               |

## 5.1. Asymptotic analytic statistics

In recent years, asymptotic analytic tests for non-zero information flow
*(H<sub>null</sub>)* at a given frequency have been derived and
validated for the PDC, rPDC, and DTF estimators (Schelter et al., 2005;
Eichler, 2006b; Schelter et al., 2009). These tests have the advantage
of requiring very little computational time, compared to surrogate
statistics. However, these tests are also based on asymptotic properties
of the VAR model, meaning they are *asymptotically* accurate and may
suffer from inaccuracies when the number of samples is not very large or
when assumptions are violated. Nonetheless, these tests can provide a
useful way to quickly check for statistical significance, possibly
following up with a more rigorous surrogate statistical test. These
tests are implemented in SIFT’s **`stat_analyticTests()`** function. To
our knowledge, SIFT is the only publically available toolbox that
implements these analytic tests.

## 5.2. Nonparametric surrogate statistics

Analytic statistics require knowledge of the probability distribution of
the estimator in question. When the distribution of an estimator is
unknown, nonparametric surrogate statistical methods may be used to test
for non-zero values or to compare values between two conditions.
Surrogate statistical tests utilize surrogate data (modified samples of
the original data) to empirically estimate the expected probability
distribution of either the estimator or a *null distribution*
corresponding to the expected distribution of the estimator when a
particular null hypothesis has been enforced. Two popular surrogate
methods, implemented in SIFT, are **bootstrap resampling, and phase
randomization.**




### 5.2.1. Bootstrap resampling

Bootstrap resampling (Efron and Tibshirani, 1994) approximates the true
distribution of an estimator by randomly resampling with replacement
from the original set of data and re-computing the estimator on the
collection of resampled data. This is repeated many (e.g., 200-2000)
times and the value of the estimator for each resample is stored. When
the procedure terminates we have an empirical distribution of the
estimator from which we can compute the expected value of the estimator,
obtain confidence intervals around the expected value, and perform
various statistical tests (t-tests, ANOVAs, etc) to compare different
values of the estimator. It can be shown that, under certain conditions,
as the number of resamples approaches infinity, the bootstrap
distribution approaches the true distribution of the data. The
convergence speed depends largely on the nature of the data, but a rule
of thumb is that 250-1000 resamples is generally sufficient to produce a
reasonable estimate of the distribution. In SIFT the bootstrap
distribution of an estimator can be obtained using the
**`stat_bootstrap()`** function. P-values for H<sub>null</sub> and
H<sub>base</sub> significance tests, as well as confidence intervals on
the estimators can be obtained via **`stat_bootSignificanceTests()`**




### 5.2.2. Phase Randomization

Phase randomization (Theiler, 1992) is a method for testing for non-zero
information flow in a dynamical system. The concept is quite simple: we
begin by constructing the expected probability distribution of the
estimator when the null hypothesis (no information flow) has been
enforced in the data. We call this the *null distribution.* An observed
value of the estimator is then compared to the quantiles of the null
distribution to obtain a significance level for rejection of the null
hypothesis for that value. Specifically, to generate our null
distribution we randomize only the phases of each time-series,
preserving the amplitude distribution. We then re-compute our estimator.
Repeating this procedure many times produces the desired null
distribution. Phase randomization implemented efficiently in SIFT by
applying a fast-fourier transform (FFT) to obtain the complex power
spectrum, replacing the phases with those of a uniform random matrix,
and finally applying the inverse FFT to obtain our surrogate data
matrix. This procedure ensures that (a) the surrogate spectral matrix is
hermitian and (b) the real part of the surrogate spectrum is identical
to that of the original data. Since our frequency-domain information
flow estimators depend critically on the relative phases of the
multivariate time-series, any observed information flow in the surrogate
dataset should be due to chance. Therefore, values of the estimator
greater than, say, 95% of the values in the null distribution should be
significant at 5% level (p \< 0.05). In SIFT, the phase-randomized null
distribution can be obtained using the **`stat_phaserand()`** function.
P-values for significance can be obtained via
**`stat_bootSignificanceTests()`**.


Importantly, the above tests (both analytic and surrogate) are only
pointwise significance tests, and therefore, when jointly testing a
collection of values (for example, obtaining p-values for a complete
time-frequency image), we should expect some number of non-significant
values to exceed the significance threshold. As such, it is important to
correct for multiple comparisons using tests such as False Discovery
Rate (FDR) (Benjamini and Hochberg, 1995). SIFT currently affords FDR
statistical correction using EEGLAB’s **`fdr()`** function with other
statistical correction methods soon to be made available.

## Practical statistics in SIFT

Once a model has been fit, and connectivity estimates computed, we often
wish to compute statistics for the dataset. As discussed in section 5.
This can be achieved in SIFT using several approaches, including
asymptotic analytic tests (for PDC, RPDC, and DTF measures) and
surrogate statistics (bootstrapping, phase randomization). The
current method to compute statistics is to export the connectivity matrices stored in the CAT substructure of the EEG dataset.

## Group analysis in SIFT

Cognitive experiments are typically carried out across a cohort of
participants and it is useful to be able to characterize difference in
brain network activity within and between groups of individuals for
different conditions. 

While such analysis is
relatively simple when performing analyses on scalp channels, it becomes
more complicated when estimating connectivity in the source domain
between dipolar IC processes. This is primarily due to the fact that it
is often difficult to equate IC sources between participants. While we
typically utilize clustering techniques to help equate dipolar sources
across participants, in some cases, a subset of participants will still
not exhibit one or more sources approximately observed in all other
participants. If one does not take into account these *missing
variables*, one may risk obtaining biased estimates of the average
connectivity across the subject population. This missing variable
problem is well-known in statistics, and several approaches have been
proposed for dealing with this. 

Currently, group analysis in the source
domain is possible using two methods: disjoint clustering, which does
not take into account the missing variable problem, but may still be
useful for a general analysis, particularly if there is high agreement
across the cohort of datasets in terms of source location and a
Bayesian mixture model approach, which provides more robust statistics
across datasets. A brief description of these methods is provided below.


6.10.1. Disjoint Clustering
---------------------------

This approach adopts a 3-stage process:

**1.** Identify K ROI’s (clusters) by affinity clustering of sources
across subject population using EEGLAB’s Measure-Product clustering.

**2.** Average all incoming and outgoing individually statistically
significant connections between each pair of ROIs to create a \[ K X K
\[x freq x time \] \] group connectivity matrix.

**3.** Visualize the results using any of SIFTs visualization routines.
This method suffers from low statistical power when subjects do not have
high agreement in terms of source locations (missing variable problem).

As mentioned in Chapter 6.8 about statistics, users need to export connectivity matrices stored in the **EEG.CAT.Conn** structure and use external software to compute significance. See chapter 

6.10.2. Bayesian Mixture Model
------------------------------

A more robust approach (in development with Wes Thompson and to be
released in SIFT 1.0b) uses smoothing splines and Monte-Carlo methods
for joint estimation of posterior probability (with confidence
intervals) of cluster centroid location and between-cluster
connectivity. This method takes into account the “missing variable”
problem inherent to the disjoint clustering approach and provides robust
group connectivity statistics.
