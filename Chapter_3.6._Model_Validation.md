There a number of criteria which we can use to determine whether we have
appropriately fit our VAR model. SIFT implements three commonly used
categories of tests: (1) checking the residuals of the model for serial
and cross-correlation (whiteness tests), (2) testing the consistency of
the model, and (3) check the stability/stationarity of the model. These
can be accessed through the SIFT GUI using **`pop_est_validateMVAR()`**.



3.6.1. Checking the whiteness of the residuals
----------------------------------------------

Recall the compact model definition from (Eq 3.2): <img src="https://latex.codecogs.com/svg.latex?X=BZ+U">. Herewe can regard the VAR\[*p*\] model coefficients *B* as a filter which
transforms innovations (random white noise), *U*, into observed,
structured data *X*. Consequently, for coefficient estimates
<img src="https://latex.codecogs.com/svg.latex?\hat{B}">, we can obtain the residuals<img src="https://latex.codecogs.com/svg.latex?\hat{U}=X-\hat{B}Z">. If we have adequately modeled the data,the residuals should be small and uncorrelated (white). Correlation
structure in the residuals means there is still some correlation
structure in the data that has not been described by our model. Checking
the whiteness of residuals typically involves testing whether the
residual autocorrelation coefficients up to some desired lag *h* are
sufficiently small to ensure that we cannot reject the null hypothesis
of white residuals at some desired significance level.



### 3.6.1.1. Autocorrelation Function (ACF) Test

The (*M* x *M*) lag *l* autocovariance matrix of the residuals is given
<img src="https://latex.codecogs.com/svg.latex?*C*<sub>*l*</sub> = *E*\[*û*<sub>*t*</sub>*û*′<sub>*t* − *l*</sub>\]">}_{h} }=({ {C}_{1} },\\ldots ,{ {C}_{h} })$</m>. The lag *l*
<img src="https://latex.codecogs.com/svg.latex?{ {R}_{l} }={ {D}^{-1} }{{C}_{l} }{ {D}^{-1} }</m> where <m>{D}">matrix, the diagonal elements being the square root of the diagonal
elements of <img src="https://latex.codecogs.com/svg.latex?{ {C}_{0} }">. We are generally interested in<img src="https://latex.codecogs.com/svg.latex?{ {H}_{0} }\text{: }{{\mathbf{R} }_{h} }=({ {R}_{1} },\ldots ,{ {R}_{h} })=0"><img src="https://latex.codecogs.com/svg.latex?{ {H}_{1} }\text{: }{ {\mathbf{R} }_{h}}\ne 0">univariate white noise processes, involves rejecting the hypothesis that
<img src="https://latex.codecogs.com/svg.latex?\hat{U}"> is white noise at the 5% level if <m>\left\| {{R}_{l} } \\right\|\>\\pm 2/\\sqrt{ {\\hat{T} }}$</m> for any lag *l*
(excluding the diagonal elements of <img src="https://latex.codecogs.com/svg.latex?{ {R}_{0} }"> which arealways 1). <img src="https://latex.codecogs.com/svg.latex?\hat{T}=TN"> is the total number of samples used inestimating the covariance. However, since this is a pointwise
significance test at the 5% level, in practice we expect one in twenty
coefficients to exceed <img src="https://latex.codecogs.com/svg.latex?2/\sqrt{ {\hat{T} }}"> in absolute valueeven if <img src="https://latex.codecogs.com/svg.latex?\hat{U}"> is white. A reasonable corrected statistic isthus the probability of a coefficient exceeding the 5% significance
bounds:


<img src="https://latex.codecogs.com/svg.latex?\rho =\frac{\text{count}\left( \left\| { {\mathbf{R} }_{h} }\right\|\>\pm 2/\sqrt{ {\hat{T} }} \right)}{\text{count}\left( {{\mathbf{R} }_{h} } \right)}=\frac{\text{count}\left( \left\| {{\mathbf{R} }_{h} } \right\|\>\pm 2/\sqrt{ {\hat{T} }} \right)}{{{M}^{2} }(h+1)-M}">

If <img src="https://latex.codecogs.com/svg.latex?\rho"> \< 0.05, or equivalently 1-<img src="https://latex.codecogs.com/svg.latex?\rho"> \> 0.95,then we cannot reject the null hypothesis at the 5% level and we accept
that the residuals are white.


Due to its simplicity, this sort of test enjoys much popularity.
However, it is important to bear in mind that the 5% confidence
intervals apply to individual coefficients (i.e., for univariate models)
and although the <img src="https://latex.codecogs.com/svg.latex?{ {R}_{i} }"> and <img src="https://latex.codecogs.com/svg.latex?{ {R}_{i} }"> areasymptotically uncorrelated for <img src="https://latex.codecogs.com/svg.latex?i\ne j"> this is not necessarilytrue for the elements of <img src="https://latex.codecogs.com/svg.latex?{ {R}_{i} }">. As such, this test maybe misleading when considering the coefficients of a multivariate model
as a group. Additionally, in small sample conditions (small
<img src="https://latex.codecogs.com/svg.latex?\hat{T}">), this test may be overly conservative such that thenull hypothesis is rejected (residuals indicated as non-white) less
often than indicated by the chosen significance level (Lutkepohl, 2006).



### 3.6.1.2. Portmanteau Tests

In the previous section, we noted that the simple asymptotic ACF test
may yield misleading results when the coefficients are considered
independently rather than as a group, derived from a multivariate
process. In contrast, *portmanteau* tests are a powerful class of test
statistics explicitly derived to test <img src="https://latex.codecogs.com/svg.latex?{ {H}_{0} }"> up to somelag *h*. SIFT implements three portmanteau test statistics: *Box-Pierce
(BPP), Ljung-Box (LBP), and Li-McLeod (LMP)*. Under the null hypothesis,
for large sample size and *h*, each of these test statistics
<img src="https://latex.codecogs.com/svg.latex?*χ*<sup>2</sup>">*M*<sup>2</sup>(*h* − *p*)
</m> degrees of freedom. A <img src="https://latex.codecogs.com/svg.latex?\rho">-value can thus be obtained bycomparing the test statistic with the c.d.f. of this distribution. If
1-<img src="https://latex.codecogs.com/svg.latex?\rho"> is greater than some value <img src="https://latex.codecogs.com/svg.latex?\rho"> (e.g., 0.05for a 5% significance level), we cannot reject the null hypothesis and
we accept that the residuals are white.

It is important to note that the Portmanteau (and autocorrelation
function) tests are only appropriate if the fitted model is stable. In
particular, an unstable model may have highly non-Gaussian residuals,
rendering these tests inappropriate.

Table 3 lists the three tests implemented in SIFT along with their test
statistics and practical notes.


<font color=royalblue>Table 3. Popular portmanteau tests for whiteness
of residuals, implemented in SIFT. Here <img src="https://latex.codecogs.com/svg.latex?\hat{T}=TN"> is thetotal number of samples used to estimate the covariance </font>



|                  |                                                                                                                                                                                                          |                                                                                                                                                                                                                     |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Portmanteau Test | Formula (Test Statistic)                                                                                                                                                                                 | Notes                                                                                                                                                                                                               |
| Box-Pierce (BPP) | <img src="https://latex.codecogs.com/svg.latex?{ {Q}_{h} }:=\hat{T}\underset{l=1}{\overset{h}{\mathop \sum } }\,\text{tr}\left( { {{ {C}'} }_{l} }C_{0}^{-1}C_{l}^{ {} }C_{0}^{-1} \right)">                                       | The original portmanteau test. Potentially overly-conservative. Poor small-sample properties.                                                                                                                       || Ljung-Box (LBP)  | <img src="https://latex.codecogs.com/svg.latex?{ {Q}_{h} }:=\hat{T}(\hat{T}+2)\underset{l=1}{\overset{h}{\mathop \sum } }\,{ {(\hat{T}-l)}^{-1} }\text{tr}\left( { {{ {C}'} }_{l} }C_{0}^{-1}C_{l}^{ {} }C_{0}^{-1} \right)">    | Modification of BPP to improve small-sample properties. Potentially inflates the variance of the test statistic. Slightly less conservative than LMP with slightly higher (but nearly identical) statistical power. || Li-McLeod (LMP)  | <img src="https://latex.codecogs.com/svg.latex?{ {Q}_{h} }:=\hat{T}\underset{l=1}{\overset{h}{\mathop \sum } }\,\text{tr}\left( { {{ {C}'} }_{l} }C_{0}^{-1}C_{l}^{ {} }C_{0}^{-1} \right)+\frac{ {{M}^{2} }h(h+1)}{2\hat{T} }"> | Further modification of BPP to improve small-sample properties without variance inflation. Slightly more conservative than LBP. Probably the best choice in most conditions.                                        |

BPP is the classical portmanteau test statistic. It can be shown that in
small sample conditions (small <img src="https://latex.codecogs.com/svg.latex?\hat{T}">) its distribution under<img src="https://latex.codecogs.com/svg.latex?*χ*<sup>2</sup>">reject the null hypothesis of white residuals even when the model was
appropriately fit.


The LBP statistic attempts to improve the small-sample properties of the
test statistic. By adjusting each covariance coefficient by its
asymptotic variance, it can be shown that under the null hypothesis, the
LBP statistic has a small-sample distribution much closer to the
asymptotic distribution than the BPP statistic. However, it can also be
shown that the variance of the LBP statistic can be inflated to
substantially larger than its asymptotic distribution.


Like LBP, the LMP statistic has better small-sample properties than BPP.
However, unlike LBP, it does so without inflating its variance. Although
less popular than LBP, it has been demonstrated that the variance of LMP
is closer to its asymptotic variance whereas LBP is more sensitive with
significance levels somewhat larger than expected when <img src="https://latex.codecogs.com/svg.latex?\hat{T}">is large. LMP is slightly conservative but the statistical power for LMP
and LBP are nearly identical. Since, in practice, it is preferable to
select the more conservative test among tests with comparable power, LMP
may represent an ideal choice of test statistic for most applications.


The interested reader should consult (Lutkepohl, 2006) and (Arranz,
n.d.)for additional details and references concerning checking the
whiteness of residuals. The whiteness of residuals can be tested in SIFT
using **`est_checkMVARWhiteness()`**



3.6.2. Checking the consistency of the model
--------------------------------------------

To address the question of what fraction of the correlation structure of
the original data is captured by our model, we can calculate the
*percent consistency* (Ding et al., 2000). We generate an ensemble, of
equal dimensions as the original data, using simulated data from the VAR
model. For both the real and simulated datasets, we then calculate all
auto- and cross-correlations between all variables, up to some
predetermined lag. Letting **<img src="https://latex.codecogs.com/svg.latex?{ {R}_{r} }">** and **<m>{{R}_{s} }$</m>** denote the vectorized correlation matrices of the real
and simulated data, respectively, the percent consistency index is given
by


<img src="https://latex.codecogs.com/svg.latex?\text{PC}=\left( 1-\frac{\left\\| { {\mathbf{R} }_{s} }-{ {\mathbf{R} }_{r} } \right\\|}{\left\\| { {\mathbf{R} }_{r} } \right\\|} \right)\times 100">∥⋅∥
</m> denotes the Euclidean (<img src="https://latex.codecogs.com/svg.latex?{ {L}_{2} }">) norm.

A PC value near 100% would indicate that the model is able to generate
data that has a nearly identical correlation structure as the original
data. A PC value near 0% indicates a complete failure to model the data.
While determining precisely what constitutes a sufficiently large PC
value is an area for future research, a rule of thumb is that is a value
of PC \> 85% suggests the model is adequately capturing the correlation
structure of the original data. The percent consistency can be
calculated in SIFT using **`est_checkMVARConsistency()`**.



3.6.3. Checking the stability and stationarity of the model
-----------------------------------------------------------

In section 3.1. we provided a condition for the stability of a
VAR\[*p*\] process. Namely, an *M*-dimensional VAR\[*p*\] process is
stable if all the eigenvalues of the (*Mp* x *Mp*) augmented coefficient
matrix **A** have modulus less than 1. Thus, a useful stability index is
the log of the largest eigenvalue <img src="https://latex.codecogs.com/svg.latex?{ {\lambda }_{max} }"> of**A**:


<img src="https://latex.codecogs.com/svg.latex?SI = *l**n*\|*λ*<sub>*m**a**x*</sub>\|">

A VAR\[*p*\] process is stable if and only if SI \< 0. The magnitude of
the SI can be loosely interpreted as an estimate of the degree to which
the process is stable. As mentioned in section 3.1. , a stable process
is a stationary process. Thus it is sufficient to test for stability of
the model to guarantee that the model is also stationary. If the model
is not stable, additional tests such as the Augmented Dickey-Fuller test
may be used to separately evaluate the stationarity of the data.
However, since we are generally interested modeling *stable* processes,
these additional stationarity tests are not implemented in SIFT. The
stability index of a fitted model can be calculated in SIFT using
**`est_checkMVARStability()`**.



3.6.4. Comparing parametric and nonparametric spectra and coherence
-------------------------------------------------------------------

Another approach sometimes used to validate a fitted VAR model is to
compare the spectra and/or pairwise coherence estimated from the
parametric models with those derived from a robust nonparametric
approach such as multitapers or wavelets. Using an equation similar to
percent consistency, we can estimate the fraction of the nonparametric
spectrum or coherence that is captured by our VAR model. Of course, here
we assuming the nonparametric spectra are optimal estimates of the true
spectra (“ground truth”), which may not be the case (interestingly, Burg
(1967; 1975) demonstrated that, if the data is generated by an AR
process and the true model order is known, AR spectral estimation is a
maximum-entropy method which means that it represents an optimal
spectral estimator). Nevertheless, if the nonparametric quantities are
carefully computed, this can be a useful validation procedure. An
upcoming release of SIFT will include routines for computing this
spectral consistency index.
