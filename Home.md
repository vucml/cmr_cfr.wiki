The cmr_cfr project (Context Maintenance and Retrieval -- Categorized Free Recall)

A note: I'm starting by putting helpful information on this front page, when there's enough detail for any one topic it can be moved to a sub-page.

### Running parameter optimization

cmr_cfr > scripts > run_tcm_cfrl.m is a script with example code of how to run some different model fits and how to use associated helper functions.  It gives examples of how to launch a set of individual subject model fits for a given experiment.   

Check out cmr_cfr > functions > model > indiv_search_cfrl.m for the code that runs parameter optimization for individual participants for a few different categorized free recall experiments.  This function does a lot!  I'm going to try to unpack its contents.

Let's start with the call signature for indiv_search_cfrl.m

``res = indiv_search_cfrl(experiment, fit, varargin)``

* ``experiment`` is a string specifying which of a few different experiments you are running parameter optimization for.  This gets inspected by the code in a few places, but primarily in a function ``get_exp_info_cfrl.m``, which defines the allowable values for this string.  Basically, you can set it to ``'cfr'``, or one of several variants of ``'cdcfr2'`` (basically specifying how you are dealing with the different distraction conditions).
* ``fit`` is a string specifying which variant of the model you want to use.  This string is processed by a function ``get_fit_info_cfrl.m``, where a switch/case block of code is used to look up the ``model_type`` string corresponding to the ``fit`` string.  The ``model_type`` string is carefully formatted to contain important information about which variant of the model should be used.  It is parsed in several places in the code to set specific model properties.

### The ``model_type`` string
* If ``model_type`` contains one of the sub-strings ``'qc'``, ``'qi'``, or ``'qci'``, these refer to the three semantic cuing mechanisms explored by Morton and Polyn (2016).

### function: get_exp_info_cfrl.m
* given a string specifying the experiment name, this helps set the file paths for key files the code will need access to, including the data structure with the behavioral data of the experiment, and the file with semantic vector space information. 
