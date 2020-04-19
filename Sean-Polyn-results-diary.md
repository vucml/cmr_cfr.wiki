### Notes regarding distributed context vs hybrid model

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