# Notes, materials, links, etc. 

## WEEK 3 (GANs with Gradient Penalty)
* Mode Collapse
e.g. 10 different modes, 1 per digit
Modes are peaks in the distribution of features
Mode collapse happens when the generator gets stuck in one mode

* Binary Cross-Entropy(BCE) Loss
GANs try to make generated distribution to be as close as possible to real distribution.
Flat regions on the cost function = vanishing gradients (unbalanced learning speed).

* Earth Mover's Distance
Measure the distance between two distributions (a function of amount and distance)
Doesn't have flat regions -> no vanishing gradient problem
Cost function continues to grow

* Wasserstein Loss
Critic output (not bounded between 0 and 1).
Critic function 1-L continuous when its gradient norm is less than or equal to 1.

* 1-Lipschitz Continuity Enforcement
Gradient Penalty: add regularization in the loss function
weight clipping and gradient penalty to enforce 1-L continuity

