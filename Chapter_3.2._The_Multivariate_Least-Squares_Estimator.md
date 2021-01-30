A parametric VAR model can be fit using a number of approaches including
multivariate least-squares approaches (e.g., MLS, ARFIT), lattice
algorithms (e.g., Vieira-Morf), or state-space models (e.g., Kalman
filtering). Here we will briefly outline the multivariate least-squares
algorithm (multichannel Yule-Walker) and encourage the interested reader
to consult (Schlögl, 2000; Lütkepohl, 2006; Schlögl, 2006) for more
details on this and other algorithms (several of which are implemented
in SIFT).

To derive the multivariate least-squares estimator, let us begin with
some definitions:


<img src="https://latex.codecogs.com/svg.latex?  \begin{align} & X:=({ {x}_{1} },\ldots ,{ {x}_{T}})\text{ (}M\text{ }\times \text{ }T\text{),} \\ & B:=(v,{{A}_{1} },\ldots ,{ {A}_{p} })\text{ (}M\text{ }\times \text{}(Mp+1)\text{),} \\ & { {Z}_{t} }:=\left\[ \begin{matrix} 1 \\ {{x}_{t} } \\ \vdots \\ { {x}_{t-p+1} } \\ \end{matrix}\right\]\text{ (}(Mp+1)\text{ }\times \text{ }1\text{),} \\ &Z:=({ {Z}_{0} },\ldots ,{ {Z}_{T-1} })\text{ ((}Mp+1)\text{}\times \text{ }T\text{),} \\ & U:=({ {u}_{1} },\ldots ,{{u}_{T} })\text{ (}M\text{ }\times \text{ }T\text{)} \\\end{align} ">


Our VAR\[p\] model (Eq 3.1) can now be written in compact form:


<img src="https://latex.codecogs.com/svg.latex?X=BZ+U"> (Eq 3.2)

Here *B* and *U* are unknown. The multivariate (generalized)
least-squares (LS, GLS) estimator of *B* is the estimator
<img src="https://latex.codecogs.com/svg.latex?\hat{B}"> that minimizes the variance of the innovation process(residuals) *U*. Namely,


<img src="https://latex.codecogs.com/svg.latex?\hat{B}=\underset{B}{\mathop{\arg\min} }\,S(B)">

where <img src="https://latex.codecogs.com/svg.latex?S(B)=\text{tr}\[(X-BZ{)}'\Sigma _{ {} }^{-1}(X-BZ)\]">.

It can be shown (Lütkepohl, 2006) that the LS estimator can be obtained
by


<img src="https://latex.codecogs.com/svg.latex?*B̂* = *X**Z*′(*Z**Z*′)<sup> − 1</sup>">

This result can be derived in several ways, however a simple approach
follows from post-multiplying


<img src="https://latex.codecogs.com/svg.latex?{ {x}_{t} }=B{ {Z}_{t-1} }+{ {u}_{t} }">

by <img src="https://latex.codecogs.com/svg.latex?{ {{Z}'}_{t-1} }"> and taking expectations:

<img src="https://latex.codecogs.com/svg.latex?E({ {x}_{t} }{ {{Z}'}_{t-1} })=BE({ {Z}_{t-1} }{ {{Z}'}_{t-1}})">

Estimating <img src="https://latex.codecogs.com/svg.latex?E({ {x}_{t} }{ {{Z}'}_{t-1} })"> by

<img src="https://latex.codecogs.com/svg.latex?\frac{1}{T}\underset{t=1}{\overset{T}{\mathop \sum } }\,{ {x}_{t} }{ {{Z}'}_{t-1} }=\frac{1}{T}X{Z}'">

we obtain the normal equations


<img src="https://latex.codecogs.com/svg.latex?\frac{1}{T}X{Z}'=\hat{B}\frac{1}{T}Z{Z}'">

and thus, <img src="https://latex.codecogs.com/svg.latex?\hat{B}=X{Z}'{ {(Z{Z}')}^{-1} }">.

The reader may note that <img src="https://latex.codecogs.com/svg.latex?\hat{B}"> is simply the product of *X*<img src="https://latex.codecogs.com/svg.latex?\hat{B}=X{ {Z}^{\dagger} }</m> where <m>{ {Z}^{\dagger } }=\text{pinv}(Z)">familiar with univariate autoregressive model fitting might also note
that (Eq 3.4) is very similar to the well-known system of Yule-Walker
equations. Hence, this can be considered an extension to the
multivariate case of the Yule-Walker algorithm for univariate AR model
fitting.


Although asymptotically optimal, the LS algorithm often suffers from
sub-optimal performance when even moderate sample sizes are available,
as compared to more robust modified LS algorithms (e.g., the stepwise
least-squares ARFIT algorithm) or non-LS algorithms (e.g., the
Vieira-Morf lattice algorithm). A detailed empirical performance
comparison of these and other algorithms can be found in (Schlögl,
2006). For this reason, SIFT abandons the LS algorithm in favor of these
more robust algorithms. The SIFT functions **`pop_est_fitMVAR()`** and
**`est_fitMVARKalman()`** provide access to various model-fitting
approaches.
