5.2. Nonparametric surrogate statistics
-----------------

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




5.2.1. Bootstrap resampling
---------------------------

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




5.2.2. Phase Randomization
--------------------------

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
