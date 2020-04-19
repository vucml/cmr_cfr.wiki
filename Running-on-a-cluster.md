### Running model fits on ACCRE (Vanderbilt cluster)
* Set up your ``startup.m`` file so it will add the necessary projects to your Matlab path.  You'll need the accre SVN project from the Polyn lab.  The ``tcm`` and ``cmr_cfr`` projects both have initialization scripts that can be called within startup.m: ``init_tcm``, ``init_cfr``.
* Load the Matlab module at the ACCRE command line: ``module load MATLAB/2019a``
* launch ``matlab``
* Try out one of the basic scripts, e.g. ``scripts/run_accre_search.m``.  Edit the ``'proj_dir'`` and ``'res_dir'`` paths as needed to reflect your local directory structure.  This function takes a string as an argument specifying which code you want to run: ``run_accre_search('hybrid_fit')``
* This function will run ``submit_searches_cfrl`` which uses ``createTask`` to submit the jobs.  It will print to screen whether it successfully submits the jobs.  Once all the jobs are submitted, you'll get the Matlab command line back, and you can quit out of Matlab.
* At the ACCRE command line: ``squeue -u your-username`` will give a list of all the jobs that you have in the queue.  For me: ``squeue -u polynsm``.

### Finding the results of a finished search
* From the ACCRE project: ``cl = getCluster()`` will give you a cluster object.
* ``cl.Jobs`` will then give you a list of your Job objects.  Anything that has a directory in your ``runs`` directory should show up in this list.  Say I run a search that starts with Job18: ``cl.Jobs(18)`` gives me details on that job.
* A full differential evolution search with the MEX code takes 2 to 2.5 hours usually for me.  In the ``run_accre_search`` code, it runs 10 replications of the search, each of which gets run as a separate task.
* There is a helper function that digs through the cluster output directories and aggregates results across your replications, finding the best-fitting parameter set for each participant: ``res = load_rep_de_cfrl(cl.Jobs(18:27))``.  Here, you can look at your ``cl.Jobs`` list to figure out the right indices.  The first column will tell you the indices to put in the parentheses, the second column will tell you the corresponding job number for each index. 

### Other notes
* ``load_rep_de_cfrl`` is a specific function that works with simulations of the categorized free recall experiments.  If this function is not appropriate, and you are looking for how to find the results of some cluster job, you can directly access the files saved in the ``runs`` directory of your home directory on ACCRE.
* Here's an example from one of my ``run_accre_searches`` runs: ``load runs/Job18/Task1.out.mat``. One of the variables in the workspace is ``argsout``, which is a cell array with a struct array in the first (and only) cell.  ``argsout{1}(1:29)``, there's one structure element for each individual participant that was fit.  ``argsout{1}(1).fstruct`` has a field ``model_type``, which is ``tcm_dc_loc``.  This structure has all the results for one of the searches, including the best-fitting parameters and the log-likelihood fitness value.
