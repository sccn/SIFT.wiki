Table 4 contains a list of the major spectral, coherence, and
GC/information flow estimators currently implemented in SIFT. Each
<img src="https://latex.codecogs.com/svg.latex?S(f),A(f),H(f),\text{and }\Sigma "><img src="https://latex.codecogs.com/svg.latex?\[(Mp)^2\times (Mp)^2\]">process. SIFT achieves this using an efficient iterative algorithm
proposed in (Barone, 1987) and based on the doubling algorithm of
(Anderson and Moore, 1979). These estimators and more can be computing
using the SIFT’s functions **`pop_est_mvarConnectivity()`** or the
low-level function **`est_mvtransfer()`**.


<font color=royalblue> Table 4. A partial list of VAR-based spectral,
coherence, and information flow / GC estimators implemented in SIFT.
</font>



<table>
<tbody>
<tr class="odd">
<td></td>
<td><p>Estimator</p></td>
<td><p>Formula</p></td>
<td><p>Primary Reference and Notes</p></td>
</tr>
<tr class="even">
<td><p><strong>Spectral M.</strong></p></td>
<td><p>Spectral Density Matrix</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? S(f)=X(f)X(f)* \ =H(f)\Sigma H(f)* "></p></td><td><p>(Brillinger, 2001)<br />
<br />
<img src="https://latex.codecogs.com/svg.latex?{ {S}_{ii} }">(f) is the spectrum for variable <em>i</em>. <img src="https://latex.codecogs.com/svg.latex?{ {S}_{ii} }"> is the cross-spectrum between variables <em>i</em> and <em>j</em>.</p></td></tr>
<tr class="odd">
<td><p><strong>Coherence Measures</strong></p></td>
<td><p>Coherency</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? &amp; { {C}_{ij} }(f)=\frac{ {{S}_{ij} }(f)}{\sqrt{ {{S}_{ii} }(f){ {S}_{jj} }(f)} } \ &amp; 0\le { {\left| { {C}_{ij} }(f) \right|}^{2} }\le 1 \ "></p></td><td><p>(Brillinger, 2001)<br />
<br />
Complex quantity. Frequency-domain analog of the cross-correlation. The magnitude-squared coherency is the coherence <img src="https://latex.codecogs.com/svg.latex?Coh_{ij}(f) = |C_{ij}(f)|^2">. The phase of the coherency can be used to infer lag-lead relationships, but, as with cross-correlation, this should be treated with caution if the coherence is low, or if the system under observation may be closed-loop.</p></td></tr>
<tr class="even">
<td><p>Imaginary Coherence (iCoh)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?iCoh_{ij} }(f)=\operatorname{Im}({ {C}_{ij} }(f))"></p></td><td><p>(Nolte et al., 2004)<br />
<br />
The imaginary part of the coherency. This was proposed as a coupling measure invariant to linear instantaneous volume-conduction. <img src="https://latex.codecogs.com/svg.latex?iCoh_{ij}(f) &gt; 0 "> only if the phase lag between i and j is non-zero, or equivalently, <img src="https://latex.codecogs.com/svg.latex?iCoh_{ij}(f) &gt; 0 "></p></td><td></td>
</tr>
<tr class="odd">
<td><p>Partial Coherence (pCoh)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? &amp; { {P}_{ij} }(f)=\frac{ {{ {\hat{S} }}_{ij} }(f)}{\sqrt{ {{ {\hat{S} }}_{ii} }(f){ {{\hat{S} }}_{jj} }(f)} } \ &amp; \hat{S}(f)=S{ {(f)}^{-1} } \ &amp; 0\le { {\left| { {P}_{ij} }(f) \right|}^{2} }\le 1 \ "></p></td><td><p>(Brillinger, 2001)<br />
<br />
The partial coherence between <em>i</em> and <em>j</em> is the remaining coherence which cannot explained by a linear combination of coherence between <em>i</em> and <em>j</em> and other measured variables. Thus, <em><img src="https://latex.codecogs.com/svg.latex?{ {P}_{ij} }(f)"></em> can regarded as the conditional coherence between <em>i</em> and <em>j</em> with respect to all other measured variables.</p></td><td></td>
</tr>
<tr class="even">
<td><p>Multiple Coherence</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?{ {G}_{i} }(f)=\sqrt{1-\frac{\det (S(f))}{ {{S}_{ii} }(f){ {\mathbf{M} }_{ii} }(f)} }"><br /><img src="https://latex.codecogs.com/svg.latex?{ {\mathbf{M} }_{ii} }(f)"> is the <strong>minor</strong> of <em>S(f)</em> obtained by removing the ith row and column of <em>S(f)</em> and returning the determinant.</p></td><td><p>(Brillinger, 2001)<br />
<br />
Univariate quantity which measures the total coherence of variable <em>i</em> with all other measured variables.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Partial Directed Coherence Measures</strong></p></td>
<td><p>Normalized Partial Directed Coherence (PDC)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? &amp; { {\pi }_{ij} }(f)=\frac{  }} \ &amp; 0\le { {\left| { {\pi }_{ij} }(f) \right|}^{2} }\le 1 \ &amp; \underset{j=1}{\overset{M}{\mathop \sum } }\,{ {\left| { {\pi }_{ij} }(f) \right|}^{2} }=1 \  "></p></td><td><p>(Baccalá and Sameshima, 2001)<br />
<br />
Complex measure which can be interpreted as the conditional granger causality from <em>j</em> to <em>i</em> normalized by the total amount of causal outflow from <em>j</em>. Generally, the magnitude-squared PDC <img src="https://latex.codecogs.com/svg.latex?{ {\left| { {\pi }_{ij} }(f) \right|}^{2} }"> is used.</p></td></tr>
<tr class="even">
<td><p>Generalized PDC (GPDC)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? &amp; { {{\bar{\pi } }}_{ij} }(f)=\frac{\frac{1}{ {{\Sigma }_{ii} }}{ {A}_{ij} }(f)}{\sqrt{ {{\sum\nolimits_{k=1}^{M}{\frac{1}{\Sigma _{kk}^{2} }\left| { {A}_{kj} }(f) \right|} }^{2} }} } \ &amp; 0\le { {\left| { {{\bar{\pi } }}_{ij} }(f) \right|}^{2} }\le 1 \ &amp; \sum\limits_{j=1}^{M}{ {{\left| { {{\bar{\pi } }}_{ij} }(f) \right|}^{2} }}=1 \  "></p></td><td><p>(Baccalá and Sameshima, 2007)<br />
<br />
Modification of the PDC to account for severe imbalances in the variance of the innovations. Theoretically provides more robust small-sample estimates. As with PDC, the squared-magnitude <img src="https://latex.codecogs.com/svg.latex?{ {\left| { {{\bar{\pi } }}_{ij} }(f) \right|}^{2} }"> is typically used.</p></td><td></td>
</tr>
<tr class="odd">
<td><p>Renormalized PDC (rPDC)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?{ {\lambda }_{ij} }(f)={ {Q}_{ij} }(f)*{ {V}_{ij} }{ {(f)}^{-1} }{ {Q}_{ij} }(f)"><br /><br />
where<br />
<br />
<img src="https://latex.codecogs.com/svg.latex?<span class="math display">{ {Q}_{ij} }(f)=\left( \begin{matrix}\operatorname{Re}[{ {A}_{ij} }(f)]  \\operatorname{Im}[{ {A}_{ij} }(f)]  \\end{matrix} \right)</span> "><br />
<img src="https://latex.codecogs.com/svg.latex?{ {V}_{ij} }(f)=\underset{k,l=1}{\overset{p}{\mathop \sum } }\,R_{jj}^{-1}(k,l){ {\Sigma }_{ii} }Z(2\pi f,k,l)"><br /><br />
<img src="https://latex.codecogs.com/svg.latex?<span class="math display">\begin{align}&amp; Z(\omega ,k,l) \&amp; =\left( \begin{matrix}\cos (\omega k)\text{cos(}\omega l)\text{  }\cos (\omega k)\sin \text{(}\omega l)  \\sin (\omega k)\text{cos(}\omega l)\text{   sin}(\omega k)\sin \text{(}\omega l)  \\end{matrix} \right) \\end{align}</span>"><br />
<strong>R</strong> is the [<img src="https://latex.codecogs.com/svg.latex?{ {(Mp)}^{2} }"> x <img src="https://latex.codecogs.com/svg.latex?{ {(Mp)}^{2} }">] covariance matrix of the VAR[<em>p</em>] process (Lütkepohl, 2006)</p></td><td><p>(Schelter et al., 2009)<br />
<br />
Modification of the PDC. Non-normalized PDC is renormalized by the inverse covariance matrix of the process to render a scale-free estimator (does not depend on the unit of measurement) and eliminate normalization by outflows and dependence of statistical significance on frequency. To our knowledge SIFT is the first publically available toolbox to implement this estimator.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Directed Transfer Function Measures</strong></p></td>
<td><p>Normalized Directed Transfer Function (DTF)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex? &amp; { {\gamma }_{ij} }(f)=\frac{  }} \ &amp; 0\le { {\left| { {\gamma }_{ij} }(f) \right|}^{2} }\le 1 \ &amp; \sum\nolimits_{j=1}^{M}{ {{\left| { {\gamma }_{ij} }(f) \right|}^{2} }}=1 \ "></p></td><td><p>(Kaminski and Blinowska, 1991; Kaminski et al., 2001)<br />
<br />
Complex measure which can be interpreted as the total information flow from <em>j</em> to <em>i</em> normalized by the total amount of information inflow to <em>i</em>. Generally, the magnitude-squared DTF <img src="https://latex.codecogs.com/svg.latex?{ {\left| { {\gamma }_{ij} }(f) \right|}^{2} }"> is used and, in time-varying applications the DTF should not be normalized.</p></td></tr>
<tr class="odd">
<td><p>Full-Frequency DTF (ffDTF)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?\eta _{ij}^{2}(f)=\frac{ {{\left| { {H}_{ij} }(f) \right|}^{2} }}{\sum\nolimits_{f}{\sum\nolimits_{k=1}^{M}{ {{\left| { {H}_{ik} }(f) \right|}^{2} }} }}"></p></td><td><p>(Korzeniewska, 2003)<br />
<br />
A different normalization of the DTF which eliminates the dependence of the denominator on frequency allowing more interpretable comparison of information flow at different frequencies.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Direct DTF (dDTF)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?\delta _{ij}^{2}(f)=\eta _{ij}^{2}(f)P_{ij}^{2}(f)"></p></td><td><p>(Korzeniewska, 2003)<br />
<br />
The dDTF is the product of the ffDTF and the pCoh. Like the PDC, it can be interpreted as frequency-domain conditional GC.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Granger-Geweke</strong></p></td>
<td><p>Granger-Geweke Causality (GGC)</p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?{ {F}_{ij} }(f)=\frac{\left( { {\Sigma }_{jj} }-(\Sigma _{ij}^{2}/{ {\Sigma }_{ii} }) \right){ {\left| { {H}_{ij} }(f) \right|}^{2} }}{ {{S}_{ii} }(f)}"></p></td><td><p>(Geweke, 1982; Bressler et al., 2007)<br />
<br />
For bivariate models (<em>M</em> = 2), this is identical to Geweke’s 1982 formulation. However, it is not yet clear how this extends to multivariate models (<em>M</em> &gt; 2).</p></td>
</tr>
</tbody>
</table>
