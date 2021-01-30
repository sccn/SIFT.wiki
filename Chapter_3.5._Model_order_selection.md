Parametric VAR model fitting really involves only one parameter: the
model order. The most common approach for model order selection involves
selecting a model order that minimizes one or more *information
criteria* evaluated over a range of model orders. Commonly used
information criteria include, Akaike Information Criterion (AIC),
Schwarz-Bayes Criterion (SBC) – also known as the Bayesian Information
Criterion (BIC) – Akaike’s Final Prediction Error Criterion (FPE), and
Hannan-Quinn Criterion (HQ). A detailed comparison of these criteria can
be found in Chapter 4.3 of (Lütkepohl, 2006). In brief, each criterion
is a sum of two terms, one that characterizes the entropy rate or
prediction error of the model, and a second term that characterizes the
number of freely estimated parameters in the model (which increases with
increasing model order). By minimizing both terms, we seek to identify a
model that is both parsimonious (does not overfit the data with too many
parameters) while also accurately modeling the data. The criteria
implemented in SIFT are defined in Table 2.


<font color=royalblue>Table 2. Information criteria for model order
selection implemented in SIFT. Variable definitions are provided in the
text below</font>



<table>
<tbody>
<tr class="odd">
<td><p>Estimator</p></td>
<td><p>Formula</p></td>
</tr>
<tr class="even">
<td><p><strong>Schwarz-Bayes Criterion</strong> (Bayesian Information Criterion)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?SBC(p)=ln\left| \tilde{\Sigma }(p) \right|+\frac{ln(\hat{T})}{ {\hat{T} }}p{ {M}^{2} }"></p></td></tr>
<tr class="odd">
<td><p><strong>Akaike Information Criterion</strong></p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?AIC(p)=ln\left| \tilde{\Sigma }(p) \right|+\frac{2}{ {\hat{T} }}p{ {M}^{2} }"></p></td></tr>
<tr class="even">
<td><p><strong>Akaike’s Final Prediction Error</strong></p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?FPE(p)=\left| \tilde{\Sigma }(p) \right|+{ {\left( \frac{\hat{T}+Mp+1}{\hat{T}-Mp-1} \right)}^{M} }"><br /><br />
and its logarithm (used in SIFT)<br />
<br />
<img src="https://latex.codecogs.com/svg.latex?ln(FPE(p))=ln\left| \tilde{\Sigma }(p) \right|+Mln\left( \frac{\hat{T}+Mp+1}{\hat{T}-Mp-1} \right)"></p></td></tr>
<tr class="odd">
<td><p><strong>Hannan-Quinn Criterion</strong></p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?HQ(p)=ln\left| \tilde{\Sigma }(p) \right|+\frac{2ln(ln(\hat{T}))}{ {\hat{T} }}p{ {M}^{2} }"></p></td></tr>
</tbody>
</table>


For a given information criterion, *IC*, we select the model order that
minimizes *IC*:


<img src="https://latex.codecogs.com/svg.latex?{ {p}_{sel} }=\underset{p}{\mathop{\arg \min } }\,IC(p)">

<img src="https://latex.codecogs.com/svg.latex?\ln \left\| \tilde{\Sigma }(p)\right\|">noise covariance matrix (prediction error) for a VAR model of order *p*
fit to the *M*-channel data, where <img src="https://latex.codecogs.com/svg.latex?\hat{T}=TN"> is the totalnumber of datapoints used to fit the model (*T* samples per trial x *N*
trials). The key difference between the criteria is how severely each
penalizes increases in model order (the second term). AIC and SBC are
the most widely used criteria, but SBC more heavily penalizes larger
model orders. For moderate and large <img src="https://latex.codecogs.com/svg.latex?\hat{T}">, FPE and AIC areessentially equivalent (see Lutkepohl (2006) p. 148 for a proof);
however, FPE may outperform AIC for very small sample sizes. HQ
penalizes high model orders more heavily than AIC but less than SBC.
Both SBC and HQ are *consistent* estimators, which means that
<img src="https://latex.codecogs.com/svg.latex?\underset{\hat{T}\to \infty }{\mathop{\lim } }\,\Pr \{{{p}_{sel} }={ {p}_{true} }\}=1">FPE.


However, under small sample conditions (small <img src="https://latex.codecogs.com/svg.latex?\hat{T}">),AIC/FPE may outperform SBC and/or HQ in selecting the true model order
(Lütkepohl, 2006). When modeling EEG data, it is common for AIC and FPE
to show no clear minimum over a reasonable range of model orders. In
this case, there may be a clear “elbow” in the criterion plotted as a
function of increasing model order, which may suggest a suitable model
order.


When selecting a model order for neural connectivity analysis, it is
important to consider the dynamics of the underlying physiological
system. In particular, one should consider the maximum expected time lag
between any two variables included the model. If we have reason to
expect a time lag of <img src="https://latex.codecogs.com/svg.latex?\tau"> seconds between any two brain<img src="https://latex.codecogs.com/svg.latex?{p}\le\tau {F_{s} }</m> where <m>{F_{s} }">rate in Hz. Additionally, we should consider that the multivariate
spectrum of a *M*-dimensional VAR\[*p*\] model has *Mp*/2 frequency
components (peaks) distributed amongst the *M* variables (there are *Mp*
complex-conjugate roots of the characteristic equation of the model).
This means that we can observe *p*/2 frequency peaks between each pair
of variables (Florian and Pfurtscheller, 1995; Schlögl and Supp, 2006).
Thus a reasonable lower bound on the model order might be twice the
number of expected frequencies plus one (for the zero-Hz peak). Tests
performed by Jansen (1981) and Florian and Pfurtscheller (1995)
demonstrated that a potentially optimal model order for modeling EEG
spectra was p=10, although little spectral differences were identified
for model orders between 9 and 13. A key point, however, is that this
was identified for a sampling rate of 128 Hz and it is known that the
optimal model order depends significantly on the sampling rate of the
process (Zetterberg, 1969).


The principle motivation behind heavy penalization of high model orders
in an information criterion is to improve forecasting performance by
reducing over-fitting. However, forecasting is not necessarily the
ultimate goal of our neural modeling approach. Furthermore, selecting a
too-small model order can severely impair our frequency resolution
(merging peaks together) as well as our ability to detect coupling over
long time lags. Where there is a question as to a suitable model order,
it is often better to err on the side of selecting a larger model order.
As such, a criterion such as HQ, which often shows a clear minimum but
affords intermediate penalization between AIC and SBC may represent an
optimal choice for neural data.


In general, it is good practice to select a model order by examining
multiple information criteria and combining this information with
additional expectations and knowledge specific to the physiological
properties of the neural system being analyzed. When possible spectra
and coherence obtained from fitted VAR models should be compared with
those obtained from non-parametric methods (such as wavelets) to
validate the model. Model order selection is often an iterative process
wherein, through model validation, we determine the quality of our model
fit, and, if necessary, revise our model specification until the data is
adequately modeled.


Model order selection is implemented in SIFT using
**`pop_est_selModelOrder()`**.
