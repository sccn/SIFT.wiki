Assume we have an M-dimensional time-series of length T (e.g., M channels of EEG data, with T time points per channel): 
<img src="https://latex.codecogs.com/svg.latex?X:={ {x}_{1}}\ldots { {x}_{T} }"> where <img src="https://latex.codecogs.com/svg.latex?{{x}_{t}}=[{{x}_{1t}}\ldots {{x}_{Mt}}{]}'">. We can represent the multivariate process at
time t as a stationary, stable vector autoregressive (VAR, MVAR, MAR)
process of order p (Henceforth we will denote this as a VAR\[p\]
process):


<img src="https://latex.codecogs.com/svg.latex?{ {x}_{t} }=v+\underset{k=1}{\overset{p}{\mathop \sum } }\,{{A}_{k} }{ {x}_{t-k} }+{ {u}_{t} }\">

Here <img src="https://latex.codecogs.com/svg.latex?v=\[{ {v}_{1} }\ldots { {v}_{M} }{\]}'"> is an (M x 1)vector of intercept terms (the mean of X), <img src="https://latex.codecogs.com/svg.latex?A_i"> are (M x M) modelcoefficient matrices and <img src="https://latex.codecogs.com/svg.latex?{ {u}_{t} }"> is a zero-mean whitenoise process with nonsingular covariance <img src="https://latex.codecogs.com/svg.latex?\Sigma">.
