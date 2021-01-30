An important result of the definition of granger causality is that it
provides a much more stringent criterion for causation (or information
flow) than simply observing high correlation with some lag-lead
relationship. A common (albiet incorrect) approach for inferring
information flow is to compute the cross-correlation (or
cross-partial-correlation) between two variables for a range of time
lags and determine whether there exists a peak in the correlation at
some non-zero lag. From this we might infer that the leading variable
“causes” – or transmits information to – the lagged variable. However,
using such an approach to infer causation, or even a direction of
information flow, can be quite misleading for several reasons.


Firstly, the cross-correlation is a symmetric measure and is therefore
may be unsuitable for identifying lag-lead relationships in systems with
feedback (closed-loop systems) (Chatfield, 1989). It is currently
understood that many neural systems exhibit feedback, albeit potentially
on a large enough time scale that the system may appear locally
open-loop. Secondly, even if the system under observation is open-loop,
a clear peak in the cross-correlation at some non-zero lag would satisfy
Axiom 1 of GC (causes must precede effects in time) but not Assumption 2
(the past of a cause must share information with the future of the
effect that cannot be explained by the past of all other measured
variables, including the effect). In this regard it is fundamentally
different than GC. As it turns out, the ability for GC to test whether
Axiom 2 holds is what makes it such a powerful tool for causal
inference, in contrast to simple correlative measures.


To illustrate: suppose we are observing two ants independently following
a pheromone trail towards some tasty morsel. The trail itself might be
meandering (for instance, let's imagine it's shaped like a 'S'), but,
starting from the beginning of the trail, each successive position on
the trail (measured in increments of ant-steps) is a deterministic
linear function of the previous two positions: in other words, it's a
zero-noise VAR\[2\] process. Let's imagine each ant sticks pretty close
- but not exactly - to the trail: each ant's position at a given point
is time is offset from the trail by a little bit of independent
zero-mean Gaussian noise. Furthermore, these ants - being remarkably
lazy - only take a step along the trail once per minute. Suppose Ant 1
sets out 1 minute before Ant 2. Imagine that every minute we record the
current position of each ant. After observing for a few hours, we'd have
two pairs of time-series indicating the (x,y) positions of each ant as a
function of time. Now, if we compute the cross-correlation between these
time-series for a range of time lags we would find, not surprisingly, a
high degree of correlation when Ant 1's position is delayed by 1 minute
with respect to Ant 2's position: so it would appear that Ant 1 is
"leading" Ant 2 by a lag of two minutes. Every time Ant 1 made a turn, 1
minute later Ant 2 made a similar turn. But we know that it would be
foolish to say that Ant 1 was “causing” the behavior of Ant 2. In fact,
not only is there no causal relationship whatsoever between the two, but
there is not even any information being transmitted between the two
ants. Each ant is independently following the pheromone trail. If we
were to have intervened at some point and tricked Ant 1 into following a
"fake" pheromone trail, Ant 2 would have continued ambling along the
original trail, oblivious to the fact that his comrade had deviated from
the straight and narrow.


Now, recall that each ant's position at a given point in time is
determined completely by a deterministic function (the 'deterministic'
VAR\[2\] process defining the pheromone trail), plus some independent
gaussian noise. In other words, each ant's position follows a
*stochastic* VAR\[2\] process. If we observed an ant for a sufficiently
long time, we could imagine learning the linear deterministic function
that specifies the underlying pheromone trail, as well as an estimate of
the variance of the noise for that ant's position. This is the process
of *fitting the VAR model to the data*. Now, once we have an accurate
model of Ant 2's behavior, then given an observation of his position, we
can almost exactly predict (*almost* because of the small, but
unpredictable, additive gaussian noise) where he will be at any future
point in time, up until he reaches the tasty morsel at the end of the
line. Importantly, knowing Ant 1's current or previous positions does
not provide us any additional information that can help improve our
prediction of Ant 2's future position; all we can obtain from Ant 1's
history is the deterministic function defining the pheromone trail
(which we already know from Ant 2) plus a random noise generator (which
tells us nothing about Ant 2's behavior). Similarly, knowing Ant 2's
past tells us nothing we didn't already know about Ant 1's future.
Consequently, while Axiom 1 of GC (temporal precedence) is satisfied,
Axiom 2 is not: there is no information in the history of either ant
that can help predict the future of the other ant above and beyond the
information already contained in each ant’s respective past. In general,
a VAR model fit using past and current observations from both ants will
be no better at predicting the future of either ant than a model fit
using only observations from that single ant. Thus, we will find that
the Granger-causality between the two ant's position time-series is
statistically equivalent to zero in both directions (Ant1-\>Ant2 and the
converse).


Since the spectral coherency is the Fourier transform of the
cross-correlation (and therefore the frequency-domain representation of
the cross-correlation), regarding inference of information flow or
causation, the same limitations hold for coherency (and its
magnitude-squared counterpart, the coherence) as for cross-correlation.
Namely, making use of the amplitude and phase of the coherency to infer
information flow in some frequency may be highly misleading. Coherence
is not a measure of information transmission *per se*, but rather
correlation between two processes at a particular frequency. A useful
analogy here, similar to our ants, is to consider two pendulums in a
vacuum swinging in synchrony at the same frequency, with one pendulum
started ¼ cycle before the other – their behavior is coherent, but is
there information exchange between them? If one pendulum is perturbed
(e.g. the oscillation amplitude is reduced), the other will continue to
oscillate unperturbed. There is, in fact, no causal relationship between
the pendulums that cannot be explained away by the past history of
either pendulum. In contrast, frequency-domain extensions of
Granger-causality condition on the past history of the processes and,
assuming all relevant variables have been included in the model, can
correctly distinguish between such spurious forms of information flow or
causation and “true" information exchange.
