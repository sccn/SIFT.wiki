


## 6.3. Causal Projection

When we are interested in visualizing the anatomical distribution of
univariate measures such as ERSP and multiple coherence, as well as
graph-theoretic measures such as causal flow and asymmetry ratio, an
alternative to creating a brainmovie is create a Causal Projection (CP)
image (Mullen et al, 2010a). CP is based on the dipole density concept
proposed by Delorme and Makeig in 2003. The basic assumption behind CP
is that each dipole located at coordinate *c* = \[x y z\] has some
spatial localization uncertainty which we will (naively) approximate by
a three-dimensional Gaussian distribution with mean µ=c and covariance
<img src="https://latex.codecogs.com/svg.latex?\Sigma ">. Furthermore, each dipole has some functional measure(spectral modulation, information outflow, etc) associated with its
source process. We can then compute the probability of observing a
dipole at a given voxel, weighted by the amplitude of the specified
measure to obtain an estimate of the likelihood of observing a source in
a particular brain location, and that source having a significant value
for the measure of interest.


Informally, the CP at a given voxel is a weighted sum of
gaussian-projected distances to all (neighboring) dipoles, each weighted
by the amplitude of the specified measure (causal outflow, ERSP, etc)
for the source associated with that dipole.


Formally, let <img src="https://latex.codecogs.com/svg.latex?w_{i}"> be the measure associated with the<img src="https://latex.codecogs.com/svg.latex?i^{th}"> dipolar source and *<img src="https://latex.codecogs.com/svg.latex?i^{th}">* be thecovariance matrix of a Gaussian reflecting the uncertainty in
localization and/or inter-subject variability of a dipole. We tesselate
the brain volume into a grid of voxels of some desired resolution (e.g.,
1 mm<sup>3</sup>). For each voxel <img src="https://latex.codecogs.com/svg.latex?j"> we then define the causalprojection value assigned to the <img src="https://latex.codecogs.com/svg.latex?j^{th}"> voxel by:

<img src="https://latex.codecogs.com/svg.latex?CP\left( j \right)=\frac{\mathop{\sum }_{i=1}^{M} w_iG(loc(i)-loc(j),\Sigma)}{Z}">

where Z is an optional normalization term to ensure a total probability
mass of 1 over the brain volume, <img src="https://latex.codecogs.com/svg.latex?loc(i)"> and <img src="https://latex.codecogs.com/svg.latex?loc(i)"> arethe 3-dimensional coordinates of voxels <img src="https://latex.codecogs.com/svg.latex?i"> and <img src="https://latex.codecogs.com/svg.latex?i">,respectively, and


<img src="https://latex.codecogs.com/svg.latex?G\left( d ,\text{ }\!\!\Sigma\!\!\text{ }\right)=\frac{1}{ {{\left( 2\pi \right)}^{3/2} }{ {\left\| \text{}\!\!\Sigma\!\!\text{ } \right\|}^{1/2} }}\text{exp}\left(-\frac{1}{2}{d'}{ {\text{ } \!\!\Sigma\!\!\text{ } }^{-1} }d\right)">

is the 3-dimensional gaussian p.d.f. centered at each of the dipoles
<img src="https://latex.codecogs.com/svg.latex?i \in {1,...,M}">.

This measure can easily be generalized to multi-subject datasets by
simply combining all dipoles, from all subjects in the same MNI
volumetric space. Figure 27 shows the result of applying Causal
Projection to a cohort of 26 subjects performing the two-back task
described earlier. Here we have projected the delta-theta band outflows
and inflows from each source that exhibited a significant difference
between *RespWrong* and *RespCorr* conditions. Note the causal source
hub in RCZp and sinks in RCZa and PPC following erroneous button
presses. We can simultaneously plot two measures (e.g., outflow and
inflow) or two conditions using gamma-corrected color mapping (lower
panel). In this manner red might represent increases in the first
measure (outflow), and green represents increases in second measure
(inflow) with the sum of the two color (yellow) representing no
difference between measures (balanced flow) and transparency
representing non-significance (no flow).


Causal projection is currently being revamped for inclusion in SIFT 0.1b
(**`pop_vis_causalProjection()`**).



![Image:images/SIFTfig27.jpg](images/SIFTfig27.jpg )

**<font color=royalblue> Figure 27. A frame (250 ms following button
press) of a Causal Projection movie computed across a cohort of 26
subjects performing the two-back CP task. Here we have projected the
delta-theta outflows and inflows from each source that exhibited a
significant difference between *RespWrong* and *RespCorr* conditions.
Note the causal source hub in RCZp and sinks in RCZa and PPC. </font>**
