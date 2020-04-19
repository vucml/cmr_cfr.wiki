The cmr_cfr project (Context Maintenance and Retrieval -- Categorized Free Recall)

### Description

CMR CFR is an analysis toolbox designed (by Neal Morton) to work with Neal's forked version of the TCM/CMR code originally from the ncms_toolbox project.

### Dependencies
* The model code is currently hosted at prestonlab > tcm as a private repository, so we may have to fork the project to make it generally accessible to the lab.
* To run the model fits on ACCRE requires having our ``accre`` toolbox checked out of SVN and set up on ACCRE.  We should move this project from SVN to GitHub.
* Some functions may call behavioral analysis functions from our EMBAM toolbox.

A note: I'm starting by putting helpful information on this front page, when there's enough detail for any one topic it can be moved to a sub-page.

### Bugs?
* cfr_wikiw2v file has sem_mat with all 1s in it.  I fixed the one in the ``refactor-search-branch`` of cmr_cfr, but it looks like there's still a corrupted copy in the ``tcm`` project.

### Running parameter optimization

``cmr_cfr > scripts > run_tcm_cfrl.m`` is a script with example code of how to run some different model fits and how to use associated helper functions.  It gives examples of how to launch a set of individual subject model fits for a given experiment.   
* ``fits = {'local' 'local_cat_wikiw2v'}`` This will run 2 separate fits using the 2 versions of the model specified by these fit strings, see below. 
* ``experiments = {'cfr'}`` This will run those 2 fits on the categorized free recall dataset from Morton et al. (2013).
* ``flags = '-t 06:00:00 --mem=12gb --cpus-per-task=12';``  This ``flags`` string is used to set details of the batch job on ACCRE.  ``-t`` specifies wall time, ``mem`` specifies RAM requested.
* ``n_rep = 10;`` This gives an example of how you might run 10 repetitions of the same search, to assess convergence.
* ``jobs{end+1} = submit_searches_cfrl(experiments, fits, flags, 'n_workers', 12);`` This helper function is pretty short, and calls ``indiv_search_cfrl.m``.  (see below for notes regarding its internals)

Check out ``cmr_cfr > functions > model > indiv_search_cfrl.m`` for the code that runs parameter optimization for individual participants for a few different categorized free recall experiments.  This function does a lot!  I'm going to try to unpack its contents.

Let's start with the call signature for ``indiv_search_cfrl.m``

``res = indiv_search_cfrl(experiment, fit, varargin)``

* ``experiment`` is a string specifying which of a few different experiments you are running parameter optimization for.  This gets inspected by the code in a few places, but primarily in a function ``get_exp_info_cfrl.m``, which defines the allowable values for this string.  Basically, you can set it to ``'cfr'``, or one of several variants of ``'cdcfr2'`` (basically specifying how you are dealing with the different distraction conditions).
* ``fit`` is a string specifying which variant of the model you want to use.  This string is processed by a function ``get_fit_info_cfrl.m``, where a switch/case block of code is used to look up the ``model_type`` string corresponding to the ``fit`` string.  The ``model_type`` string is carefully formatted to contain important information about which variant of the model should be used.  It is parsed in several places in the code to set specific model properties.
* ``varargin`` allows the user to specify some extra optional arguments as property/value pairs.  To specify these, the user adds pairs of input arguments, where the first argument is a string specifying the property, and the second argument is the value to be assigned to that property.  Here the user can specify ``n_search`` (how many times to replicate a parameter search), ``n_workers`` (how many parallel workers to try to launch with Matlab's parallel processing system), ``search_type`` (which search algorithm to use, e.g., ``de`` for differential evolution), and ``subject`` (if you want to only run fits for a subset of participants).

### The ``model_type`` string
* The user specifies a ``fit`` string which is used to look up the corresponding ``model_type`` string in the ``get_fit_info_cfrl`` function.  The ``model_type`` string is parsed in ``model_features_cfrl`` as well as elsewhere.
* If ``model_type`` contains one of the sub-strings ``'qc'``, ``'qi'``, or ``'qci'``, these refer to the three semantic cuing mechanisms explored by Morton and Polyn (2016).  These use the pairwise similarity scores from a semantic model like wikiw2v to guide semantic organization, as opposed to the semantic vectors themselves.  ``'qc'`` refers to semantic context cuing, in which these semantic associations are embedded in the wfc or wcf matrix (allowing the drifting context representation to activate semantic associates of the items whose contextual features are currently active).  ``'qi'`` refers to the item-based semantic cuing, in which semantic associations are only activated on the basis of the previously recalled item (this version of cuing was much more successful than the ``'qc'`` version).  ``'qci'`` allows for a blend of the two mechanisms.  If ``'qi'`` is active, then ``param.I`` will be set to 1, and ``param.Sfc`` and ``param.Scf`` will control the strength of the semantic associations.  This may be confusing, as ``Scf`` implies that the associations are embedded in the context-to-item associations, but if ``param.I`` is 1, this will act like a feature-to-feature semantic strength.
* if model_type contains ``'_dc'``, this refers to the distributed context mechanism that we are exploring in a manuscript in preparation.  If ``'_dc'`` is present, then there are some other strings the code looks for to determine which components of context are being used.  ``'_loc'`` refers to the localist context units used in the standard implementations of TCM & CMR.  ``'_cat'`` allows items to activate category context units, which for this experiment are 3 context units that serve as category labels.  ``'wikiw2v'`` allows items to activate their distributed semantic representation in context, as defined by the vectors matrix in the wikiw2v semantic model.  One of the key functions here is ``prep_param_cfrl.m``.

### The heart of parameter optimization
* At the heart of the process of parameter optimization is the model function used to generate a likelihood score for a given set of parameters.  This is specified with ``f_logl`` as a function handle with the default value ``@logl_mex_tcm``.  The ``mex`` part means this is the version of the log-likelihood function that uses compiled C-code.
* The ``flogl`` function handle gets added as a field on a structure called ``fstruct``, which is passed to the ``eval_param_tcm`` function (in the ``tcm`` project, ``tcm/lib/tcm/eval_param_tcm.m``).
* The ``indiv_search_cfrl`` code creates an anonymous function handle which bundles together the ``eval_param_tcm`` function with the ``fstruct`` structure using this syntax: ``f = @(x) eval_param_tcm(x, fstruct);``  After this, ``f`` is ready to be passed into one of the search functions like ``de_search`` (differential evolution parameter optimization function).

### structure: the "function structure" ``fstruct``
* The ``fstruct`` structure is how the code passes arbitrary information into the simulation function executed by the parameter optimizer (whether differential evolution, particle swarm, &c).
* ``fstruct.data`` is a standardized data structure with the observed behavioral data that is being fit.
* ``fstruct.param_info`` is a structure containing information about which model parameters are being searched over, and what the allowable ranges are for those parameters.
* ``fstruct.f_logl`` is the function handle for the log-likelihood function, which may either wrap a set of compiled MEX functions or an equivalent set of matlab functions.
* ``fstruct.f_check_param`` is a function handle for a helper function that checks that the parameter structure being evaluated is properly formatted, and also converts the parameter values proposed by the optimization function into fields on a parameter structure.

### function: indiv_search_cfrl.m
* [Lines 46-58] Process the varargin property/value pairs using ``propval`` to set basic features of the search.
* Set up the pool of parallel workers
* Create the ``simdef`` structure using ``sim_def_cfrl``
* Call ``search_opt_cfrl`` to set the parameters of the search algorithm (e.g., ``de`` / differential evolution)
* Start populating the ``fstruct`` structure with ``data`` and ``param_info``
* Use ``prep_param_cfrl`` to put the semantic vectors on the param structure.
* Set the log-likelihood function ``f_logl`` and the function to check parameters.
* [Lines 88-114] Set the random stream such that if you are running multiple searches they are assigned different random streams.
* [Lines 116-126] Call the subfunction ``run_search`` multiple times to actually launch the optimization for individual participants.  The code does this with a parfor loop if you have parallel processing configured, otherwise it uses a for loop.  This returns a cell array with the results for individual participants.

### function: get_exp_info_cfrl.m
* given a string specifying the experiment name, this helps set the file paths for key files the code will need access to, including the data structure with the behavioral data of the experiment, and the file with semantic vector space information. 

### function: prep_param_cfrl.m
* Call signature: ``param = prep_param_cfrl(param, simdef, category)``
* ``param`` is the parameters structure for the CMR model.
* ``simdef`` is a structure created by sim_def_cfrl, which contains a subfield ``opt`` created by ``model_features_cfrl.m``.  ``opt`` specifies whether semantic cuing is used (``qsem``), and whether specific components of distributed context are being used (``sem``, ``loc``, ``cat``).
* ``category`` is a vector with one element for each item in the wordpool, specifying the category label of that item.
* For each of the distributed context components, this function creates a corresponding set of vectors that get saved on the param structure (elsewhere, these vectors are embedded in the wfc matrix of the model, so that activating an item's localist representation will activate the full distributed context representation).

### function: submit_searches_cfrl.m
* Call signature: ``job = submit_searches_cfrl(experiments, fits, flags, varargin)``
* ``job`` is a handle to the submitted job (uses the batch scheduler system supported by our ``accre`` project).
* ``experiments`` is a cell array of strings specifying which experiment each fit is fitting.
* ``fits`` is a cell array of strings specifying which model variant should be used for each fit.
* ``flags`` sets options for ACCRE including wall time, disk space, number of processors, etc.
* The code in here shows how to set up tasks for specific jobs

### function: check_param_cfrl.m
* This function contains some surprisingly critical code (by its name it just looks like it checks the parameters).
* ``loc_vec``, ``cat_vec``, and ``sem_vec`` are created in ``prep_param_cfrl.m``
* [Line 52-59] Creates a temporary variable ``x``, where these vectors are concatenated with one another.  ``x`` is then normalized so each vector is of unit length.  The normalized ``x`` is then stored on the parameter structure as ``pre_vec``.
* In ``init_network_tcm.m``, existence of ``pre_vec`` parameter tells the code that distributed context is true (``net.dc = true``), and then the ``pre_vec`` columns corresponding to the study items from the simulated trial are copied to a matrix ``item_vecs``. It looks like if ``net.dc`` is true, then ``param.Dfc`` and ``param.Dcf`` get hijacked.  Instead of controlling the strength of the diagonal elements of wfc / wcf, they scale the ``item_vecs``, which are then added to the item-specific columns of the ``w_fc_pre`` and ``w_cf_pre`` matrices.  The parameter preserves its spirit, in that the diagonal elements of ``'w_fc'``are meant to represent pre-existing semantic associations.
