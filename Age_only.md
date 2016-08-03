# Model: Age_only

**Description:** This is a Cormack-Jolly-Seber model for estimating age-specific survival depending on n_g number of age groups.

**Data and inputs:**
* Capture history (CH): Should consist of Capture-mark-recapture data of 0s and 1s as a matrix.
* n_g: Specifies number of age groups, where each age group corresponds to the same 'time step' as the CH.

**Assumptions:**
* All individuals are first caught at age 1.

### Model details:
Priors:

MCMC settings: