### Running model fits on ACCRE (Vanderbilt cluster)
* Set up your ``startup.m`` file so it will add the necessary projects to your Matlab path.  You'll need the accre SVN project.  The ``tcm`` project has an ``init_tcm`` function that can be called within startup.m, and ``cmr_cfr`` has ``init_cfr``.
* Load the Matlab module at the ACCRE command line: ``module load MATLAB/2019a``
* Try out one of the basic scripts, e.g. ``scripts/run_accre_search.m``.  Edit the ``'proj_dir'`` and ``'res_dir'`` paths as needed to reflect your local directory structure.