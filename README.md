# Estimating Closeness to Knowing

People routinely estimate how far they are from understanding
something new, even before they have seen the material. We
ask where these closeness-to-knowing (COK) estimates come
from, and whether an ideal Bayesian learner can capture them.
We build a learner that infers Boolean rules from labeled examples under a simplicity prior, in the style of the Rational Rules
model. The learner “knows” a concept once its most probable rule passes a posterior threshold, and its closeness is the
number of additional examples it expects to need, computed
by simulating future evidence from its own current beliefs.
In simulations on the six concept types of Shepard, Hovland,
and Jenkins (1961), this normative measure reproduces the human difficulty ordering but diverges from a recent-accuracy
heuristic: accuracy saturates while rival rules still hold substantial posterior mass. In a pilot category-learning experiment
(N = 14; Types I, IV, and VI), we periodically asked participants how many more examples they needed. Their answers
fell with learning and were larger for harder concepts, but
were roughly a third the size of the model’s. Normative closeness tracked participants’ answers (mean within-participant
ρ = .58, excluding one outlier), as did posterior entropy and
top-hypothesis probability, yet participants’ own recent accuracy was the best single predictor (ρ = .68). People appear to
judge closeness to knowing mainly from how well they have
been doing, with some additional sensitivity to their remaining
uncertainty
The code for the pilot human experiment can be found here: https://github.com/MaeveZim/concept-pilot

Final Project for MIT 9.66/6.4120 Computational Cognitive Science. 
