# Estimating Closeness to Knowing

People routinely estimate how far they are from understanding
something new, even when they have never seen the material
before. We ask where these closeness-to-knowing (COK) estimates come from, and whether an ideal Bayesian learn can
capture them. We build a learner that infers Boolean rules
from labeled examples under a simplicity prior, which follows
the style of the Rational Rules model. We define ”knowing”
as the point at which the learner’s most probable rule passes a
posterior threshold. Closeness is then the number of additional
examples the learner expects to need, which it computes by
simulating future examples from its own current beliefs. We
compare this normative measure to simpler heuristics, namely
recent accuracy and posterior entropy, on the classic Shepard,
Hovland, and Jenkins (1961) concept types. In simulation, every measure orders the concepts by their known difficulty for
people, but the measures disagree on specific trials: accuracy
levels off before the learner has ruled out competing rules. We
then designed a category-learning task that asks people how
many more examples they need, on trials chosen to maximize
this disagreement.

The code for the pilot human experiment can be found here: https://github.com/MaeveZim/concept-pilot

Final Project for MIT 9.66/6.4120 Computational Cognitive Science. 
