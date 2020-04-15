The cmr_cfr project (Context Maintenance and Retrieval -- Categorized Free Recall)

A note: I'm starting by putting helpful information on this front page, when there's enough detail for any one topic it can be moved to a sub-page.

### Running parameter optimization

cmr_cfr > scripts > run_tcm_cfrl.m is a script with example code of how to run some different model fits and how to use associated helper functions.  It gives examples of how to launch a set of individual subject model fits for a given experiment.   

Check out cmr_cfr > functions > model > indiv_search_cfrl.m for the code that runs parameter optimization for individual participants for a few different categorized free recall experiments.  This function does a lot!  I'm going to try to unpack its contents.

 
