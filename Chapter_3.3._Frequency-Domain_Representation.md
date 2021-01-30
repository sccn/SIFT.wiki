Electrophysiological processes generally exhibit oscillatory structure,
making them well suited for frequency-domain analysis (Buzsaki, 2006). A
suitably fit autoregressive model provides an idealized model for the
analysis of oscillatory structure in stochastic time series (Burg, 1967;
Zetterberg, 1969; Burg, 1975; Neumaier and Schneider, 2001). From the AR
coefficients, we can obtain a number of useful quantities including the
*spectral density matrix* and the *transfer function* of the process.
From these and related quantities we can obtain power spectra, coherence
and partial coherence, Granger-Geweke causality, directed transfer
function, partial directed coherence, phase-locking value, and a number
of other quantities increasingly being used by the neuroscience
community to study synchronization and information flow in the brain
(Pereda et al., 2005; Schelter et al., 2006).


To obtain our frequency-domain representation of the model, we begin
with our VAR\[p\] model from (Eq 3.1). For simplicity, we will assume
the process mean is zero:


<img src="https://latex.codecogs.com/svg.latex?{ {x}_{t} }=\underset{k=1}{\overset{p}{\mathop\sum} }\,{ {A}_{k} }{ {x}_{t-k} }+{ {u}_{t} }">

Rearranging terms we get


<img src="https://latex.codecogs.com/svg.latex?{ {u}_{t} }=\sum\limits_{k=0}^{p}{ {{ {\hat{A} }}_{k} }{ {x}_{t-k} }\text{ where }{ {{\hat{A} }}_{k} }=-{ {A}_{k} }\text{ and }{ {{\hat{A} }}_{0} }=-I}">

Z-transforming both sides yields:


<img src="https://latex.codecogs.com/svg.latex?*U*(*f*) = *A*(*f*)*X*(*f*)">

<img src="https://latex.codecogs.com/svg.latex?A(f)=\underset{k=0}{\overset{p}{\mathop \sum } }\,{ {\hat{A} }_{k} }{ {e}^{-i2\pi fk} }">

Premultiplying by <img src="https://latex.codecogs.com/svg.latex?A{ {(f)}^{-1} }"> and rearranging terms weobtain:


<img src="https://latex.codecogs.com/svg.latex?*X*(*f*) = *A*(*f*)<sup> − 1</sup>*U*(*f*) = *H*(*f*)*U*(*f*)">

Here *X(f)* is the (*M* x *M*) spectral matrix of the multivariate
<img src="https://latex.codecogs.com/svg.latex?A{{(f)}^{-1} } = H(f)">that *H(f)* transforms the noise input *(U)* into the structured
spectral matrix. This should give us a hint that analysis of *H(f)* (and
*A(f)*) will help us in identifying the structure of the modeled system
(including information flow dynamics). The spectral density matrix of
the process (which contains the auto-spectrum of each variable (at
frequency *f*) on the diagonals and the cross-spectrum on the
off-diagonals) is given by:


<img src="https://latex.codecogs.com/svg.latex?*S*(*f*) = *X*(*f*)*X*(*f*) \*  = *H*(*f*)*Σ**H*(*f*)\*">

<img src="https://latex.codecogs.com/svg.latex?S(f),A(f),H(f)\text{ and}\Sigma ">relevant to the study of oscillations, information flow, and coupling in
neural systems.
