# Model: Age-only

**Description:** This is a Cormack-Jolly-Seber model for estimating age-specific survival depending on n_g number of age groups and yearly recapture probability (random effect).

**Data and inputs:**
* Capture history (CH): Should consist of Capture-mark-recapture data of 0s and 1s as a matrix.
* n_g: Specifies number of age groups, where each age group corresponds to the same 'time step' as the CH.

**Assumptions:**
* All individuals are first caught at age 1.

### Model details:
**Parameter outputs:**
* beta: Age-specific survival for each age group.
* p.t:  Recapture probability with a yearly random effect.

**Priors:**
* beta: Uninformative uniform distribution bound at 0 and 1.
* p.t:  Uninformative uniform distribution bound at 0 and 1.

**MCMC settings:**
* Iterations: 100,000
* Burnin: 10,000
* Thinning: 3
* Chains: 3