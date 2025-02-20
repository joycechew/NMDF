# Nonnegative manifold data factorization

This repository contains the data and code for the main algorithms and experiments from

        [1] J. Chew, W. Diepeveen, D. Needell.  
        Curvature corrected nonnegative manifold data approximation.

Setup
-----

The recommended (and tested) setup is based on MacOS 13.4 running Julia 1.8.5. Clone the repository and activate the environment

    julia> ]
    (v1.8) pkg> activate .
    (env)  pkg> instantiate


Reproducing the experiments in [1]
----------------------------------

The following jupyter notebooks have been used to produce the results in [1]. 
The data and figures are generated after running the notebooks. 

* Computing all low rank approximations:

    experiments/IIT/notebooks/NMDF_IIT_experiments.ipynb

* Generating all figures:

    experiments/IIT/notebooks/NMDF_IIT_figures.ipynb

