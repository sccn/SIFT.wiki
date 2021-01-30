{ {BFSIFT\|Chapter 3. Multivariate Autoregressive Modeling\|Chapter 3.
Multivariate Autoregressive Modeling\|Chapter 3.2. The Multivariate
Least-Squares Estimator\|Chapter 3.2. The Multivariate Least-Squares
Estimator} }

We assume two basic conditions regarding the data X and its associated
VAR\[p\] model: *stationarity* and *stability*. A stochastic process X
is *weakly stationary* (or *wide-sense stationary* (WSS)) if its first
and second moments (mean and covariance) do not change with time. In
other words <img src="https://latex.codecogs.com/svg.latex?E({ {x}_{t} })=\mu"> for all *t* and <m>E\[({{x}_{t} }-\\mu )({ {x}_{t-h} }-\\mu {)}'\]=\\Gamma (h)=\\Gamma
(-h{)}'$</m> for all *t* and *h*=0,1,2, … where *E* denotes expected
value. A VAR\[p\] process is considered *stable* if its reverse
characteristic polynomial has no roots in or on the complex unit circle.
Formally, <img src="https://latex.codecogs.com/svg.latex?{ {x}_{t} }"> is stable if



<img src="https://latex.codecogs.com/svg.latex? \begin{align}& \det ({ {I}_{Mp} }-Az)\ne 0\text{ for }\left\| z \right\|\le 1\text{ where} \\& \mathbf{A}:=\underset{(Mp\text{ }\times \text{ }Mp)}{\mathop{\left\[ \begin{matrix}{ {A}_{1} } & { {A}_{2} } & \cdots  & { {A}_{p} }  \\{ {I}_{M} } & 0 & \cdots  & 0  \\\vdots  & \ddots  & {} & \vdots   \\0 & \cdots  & { {I}_{M} } & 0  \\\end{matrix} \right\]} }\,  \\\end{align}">


Equivalently, <img src="https://latex.codecogs.com/svg.latex?{ {x}_{t} }"> is stable if all eigenvalues of **A**have modulus less than 1 (Lütkepohl, 2006). A stable process is one that
will not diverge to infinity (“blow up”). An important fact is that
stability implies stationarity – thus it is sufficient to test for
stability to ensure that a VAR\[p\] process is both stable and
stationary. SIFT performs a stability test by analyzing the eigenvalues
of **A**.

{ {BFSIFT\|Chapter 3. Multivariate Autoregressive Modeling\|Chapter 3.
Multivariate Autoregressive Modeling\|Chapter 3.2. The Multivariate
Least-Squares Estimator\|Chapter 3.2. The Multivariate Least-Squares
Estimator} } [Category:SIFT.Ch3](/Category:SIFT.Ch3 "wikilink")
[Category:SIFT](/Category:SIFT "wikilink")