# Model: Sex-only-interactive & Sex-only-additive

**Model description:**
There are two sex-only models: an interactive and additive model. The interactive model assumes that the survival of each sex can vary independently over time, while the additive model assumes survival varies in parallel over time.

**Data and inputs**
* Capture history (CH): Data on capture-mark-recapture data
* group: Vector specifying the sex of each individual (each row corresponds to the same row of the CH)

**Assumptions**

# Interactive sex effect

## Model details:

**Priors**
* gamma (time effect): Normal distribution with mean 0 and standard deviation 0.001.
* beta: Beta of the first group is 0, while the second group is a Normal distribution with mean 0 and standard deviation 0.001. This means that the model is focusing on the different of group 2 compared to group 1.
* p.g: Uniform distribution bound at 0 and 1.

**MCMC Settings**
* Iterations: 5000
* Burnin: 2000
* Chains: 3
* Thinning: 3

## Model outputs and graphs:

**Parameter outputs: posterior distributions**
* p.g: Probability of recapture for group 1 and 2.
* phi.g1: Survival probability of group 1 over time.
* phi.g2: Survival probability of group 2 over time.

**Graphical outputs**
* Mean and 95% credible interval for Survival of each group plotted over time.

# Additive sex effect

## Model details:

**Priors**
* eta.phi: Uniform distribution bound at 0 and 1.
* p.g: Uniform distribution bound at 0 and 1.

**MCMC Settings**
* Iterations: 5000
* Burnin: 2000
* Chains: 3
* Thinning: 3

## Model outputs and graphs:

**Parameter outputs: posterior distributions)**
* eta.phi: Survival estimate at each time step for each group
* p.g: Recapture probability of each group

**Graphical outputs**
* Mean and 95% credible interval for Survival of each group plotted over time.