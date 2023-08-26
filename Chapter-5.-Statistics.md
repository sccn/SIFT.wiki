When making inferences about information flow or causation in the neural
systems, it is highly important to also produce confidence intervals and
statistical significance thresholds for the estimator. The most common
statistical tests used in neural system identification are listed in
Table 5. Statistical routines in SIFT are designed to address one or
more of these three tests and currently fall under two main categories:
non-parametric surrogate statistics, and asymptotic analytic statistics.



<font color=royalblue>Table 5. Common statistical tests. Here C(i,j) is
the measured information flow from process *j* to process *i*.
C<sub>null</sub> is the expected measured information flow when there is
no true information flow, C<sub>base</sub> is the expected information
flow in some baseline period. </font>

|                              |                                                  |                                                                                                |                                    |
|------------------------------|--------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------|
| Test                         | Null Hypothesis                                  | What question are we addressing?                                                               | Applicable Methods                 |
| **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }">** | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }">**                          | Is there significantly non-zero information flow from process *j* <img src="https://latex.codecogs.com/svg.latex?{ {H}_{null} }"> *i* ?         | Phase randomization Analytic tests || **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{base} }">** | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{base} }">**       | Is there a difference in information flow relative to the baseline?                            | Bootstrap resampling               || **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{AB} }">**   | **<img src="https://latex.codecogs.com/svg.latex?{ {H}_{AB} }">** | Is there a difference in information flow between experimental conditions/populations A and B? | Bootstrap resampling               |

5.1. Asymptotic_analytic_statistics
--------------------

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