# Model: Sex and Age

**Model description:** Cormack-Jolly-Seber model for estimating survival based on both an age and sex effect, and sex-specific recapture probability.

**Data and inputs**
* Capture history (CH): Should consist of the Capture-Mark-Recapture data of 0s and 1s as a matrix.
* n_g: Specifies number of age groups, where each age group corresponds to the same 'time step' as the CH.
* group: Vector specifying the sex of each individual. Each row corresponds to the same as the CH.

**Assumptions**

## Model details:

**Specifics**
* No time effects assumed for survival.

**Priors**
* eta.phi: Uniform distribution bound at 0 and 1.
* p.g: Uniform distribution bound at 0 and 1. 

**MCMC Settings**
* Iterations: 50,000
* Burnin: 5,000
* Chains: 3
* Thinning: 3

## Model outputs and graphs:

**Parameter outputs (posterior distributions)**
* eta.phi: Age- and sex-specific survival.
* p.g: Sex-specific recapture probability (no time effect).

**Graphical outputs**
* Mean and 95% credible interval for each age- and sex-specific estimate.