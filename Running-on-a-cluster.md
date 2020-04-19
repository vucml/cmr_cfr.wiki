### Running model fits on ACCRE (Vanderbilt cluster)
* Set up your ``startup.m`` file so it will add the necessary projects to your Matlab path.  You'll need the accre SVN project.  The ``tcm`` project has an ``init_tcm`` function that can be called within startup.m, and ``cmr_cfr`` has ``init_cfr``.
* Load the Matlab module at the ACCRE command line: ``module load MATLAB/2019a``
* Try out one of the basic scripts, e.g. ``scripts/run_accre_search.m``.  Edit the ``'proj_dir'`` and ``'res_dir'`` paths as needed to reflect your local directory structure.

### Finding the results of a finished search
* From the ACCRE project: ``cl = getCluster()`` will give you a cluster object.
* ``cl.Jobs`` will then give you a list of your Job objects.  Anything that has a directory in your ``runs`` directory should show up in this list.  My search above started with Job18: ``cl.Jobs(18)`` gives me details on that job.
* I recovered the results of my 10 replications of ``dc_local``, ``dc_local_cat``, and ``dc_local_cat_wikiw2v``, using:  ``res = load_rep_de_cfrl(cl.Jobs(18:27))``.  Then I saved the results in ``~/sims/cfr/res_local_cat_wikiw2v_variants.mat``.  This save file is over 2GB.
* ``sum([res.cfr_local.stats(:).fitness])`` -> 27296
* ``sum([res.cfr_local_cat.stats(:).fitness])`` -> 26068
* ``sum([res.cfr_local_cat_wikiw2v.stats(:).fitness])`` -> 25967
* My 10 replications of ``fit: 'hybrid_dc_loc_cat_qi'`` are running in Jobs 38 to 47.
* ``sum([res.cfr_hybrid_dc_loc_cat_qi.stats(:).fitness])`` -> 26085 (there was a bug: sem_mat all 1s)
* Pushed fix to sem_mat, re-running these hybrid fits as Jobs 48 to 57.
* ``cfr_hybrid_dc_loc_cat_qi`` results ``sum(res.logl)`` -> 25892 (better way to get overall fitness!)
* Hybrid model with category information in context but distributional semantic context in the feature layer is preferred over one with both category information and distributional semantic context in the context layer.  It is better to have distributional semantic information somewhere in the model vs not at all, and even better when the distributional semantic information is short-lived, and isn't integrated into the context representation.
* Move this to a separate page for describing results and interpretation. 

### Notes
* I created the ``run_accre_search`` function to store the different calls to ``submit_searches_cfrl``.  
* ``load runs/Job18/Task1.out.mat`` one of the variables in the workspace is ``argsout``, which is a cell array with a struct array in the first (and only) cell.  ``argsout{1}(1:29)``, there's one structure element for each individual participant that was fit.  ``argsout{1}(1).fstruct`` has a field ``model_type``, which is ``tcm_dc_loc``.  This structure has all the results for one of the searches, including the best-fitting parameters and the log-likelihood fitness value.  At this point it looks like these didn't save to disk in the results directory, I'm not sure why.  I believe Neal has some scripts for grabbing results from the Task output structure, perhaps because this is a common occurrence.
* Localist context, Job 18: ``sum([argsout{1}(:).fitness]) = 27322``
* Localist context, Job 19: ``sum([argsout{1}(:).fitness]) = 27314`` (there will be 10 of these)
* 27322, 27314, 27326, 27316
* As this is just running maximum likelihood estimation, I think the right thing to do is just take the parameter settings associated with the best likelihood for each participant.

* Participant 1, full dc search, logl = 853.4931
* Participant 1, hybrid search, logl = 860.9724.  Problem with hybrid search: It is using the corrupted semantic similarity scores that are all set to 1.0.
