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
