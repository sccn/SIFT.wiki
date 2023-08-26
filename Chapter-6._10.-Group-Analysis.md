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
