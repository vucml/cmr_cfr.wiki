The cmr_cfr project (Context Maintenance and Retrieval -- Categorized Free Recall)

CMR CFR is an analysis toolbox designed (by Neal Morton) to work with Neal's forked version of the TCM/CMR code originally from the ncms_toolbox project.  This model code is currently hosted at prestonlab > tcm as a private repository, so we may have to fork the project to make it generally accessible to the lab.

A note: I'm starting by putting helpful information on this front page, when there's enough detail for any one topic it can be moved to a sub-page.

### Running parameter optimization

``cmr_cfr > scripts > run_tcm_cfrl.m`` is a script with example code of how to run some different model fits and how to use associated helper functions.  It gives examples of how to launch a set of individual subject model fits for a given experiment.   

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

### function: get_exp_info_cfrl.m
* given a string specifying the experiment name, this helps set the file paths for key files the code will need access to, including the data structure with the behavioral data of the experiment, and the file with semantic vector space information. 

### function: prep_param_cfrl.m
* Call signature: ``param = prep_param_cfrl(param, simdef, category)``
* ``param`` is the parameters structure for the CMR model.
* ``simdef`` is a structure created by sim_def_cfrl, which contains a subfield ``opt`` created by ``model_features_cfrl.m``.  ``opt`` specifies whether semantic cuing is used (``qsem``), and whether specific components of distributed context are being used (``sem``, ``loc``, ``cat``).
* ``category`` is a vector with one element for each item in the wordpool, specifying the category label of that item.
* For each of the distributed context components, this function creates a corresponding set of vectors that get saved on the param structure (elsewhere, these vectors are embedded in the wfc matrix of the model, so that activating an item's localist representation will activate the full distributed context representation).
