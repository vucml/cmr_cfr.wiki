### Notes regarding getting best-fits and summary statistics for the distributed context models  

* I created a script: ```cmr_cfr/scripts/run_best_param_generative_cfrl.m```.  It calls a function: ```cmr_cfr/functions/model/run_res_indiv_best_params_cfrl.m``` which loads in the results structure for a particular model variant, runs generative simulations for each participant, and stitches these together into a single data structure.
* I currently have data structures (```n_rep = 10```) for the I, IC, and ICS variants of the model, saved locally in ```~/Science/Analysis/catFR/sims/``` as ```cfr_local_stats.mat```, ```cfr_local_cat_stats.mat```, and ```cfr_local_cat_wikiw2v_stats.mat```. 
* I now have run summary statistics for all 7 model variants, saved on my MBP.  The parameter structures are saved on ACCRE in ```scratch/polynlab/polynsm/sims/cfr```.

### Notes regarding distributed context vs hybrid model

* I recovered the results of my 10 replications of ``dc_local``, ``dc_local_cat``, and ``dc_local_cat_wikiw2v``, using:  ``res = load_rep_de_cfrl(cl.Jobs(18:27))``.  Then I saved the results in ``~/sims/cfr/res_local_cat_wikiw2v_variants.mat``.  This save file is over 2GB.
* ``sum([res.cfr_local.stats(:).fitness])`` -> 27296
* ``sum([res.cfr_local_cat.stats(:).fitness])`` -> 26068
* ``sum([res.cfr_local_cat_wikiw2v.stats(:).fitness])`` -> 25967
* My 10 replications of ``fit: 'hybrid_dc_loc_cat_qi'`` are running in Jobs 38 to 47.
* ``sum([res.cfr_hybrid_dc_loc_cat_qi.stats(:).fitness])`` -> 26085 (there was a bug: sem_mat all 1s)
* Pushed fix to sem_mat, re-running these hybrid fits as Jobs 48 to 57.
* ``cfr_hybrid_dc_loc_cat_qi`` results ``sum(res.logl)`` -> -25892 (better way to get overall fitness!)
* Hybrid model with category information in context but distributional semantic context in the feature layer is preferred over one with both category information and distributional semantic context in the context layer.  It is better to have distributional semantic information somewhere in the model vs not at all, and even better when the distributional semantic information is short-lived, and isn't integrated into the context representation.

An attempt to generate a text explanation of all this:  Morton & Polyn (2016) found that a model where semantic information does not get into context did better explaining performance than a model where semantic information is integrated into context.  This was across 3 substantial data-sets.  There’s still semantic information in the model, but it is short lived, it doesn’t show integrative properties.  Basically the semantic information lives in the feature layer; when a given item is remembered, its semantic representation is activated in the feature layer, and this semantic representation spreads activation to related semantic representations, influencing the next recall event.  (but then it fades away, in terms of semantic influence, the current recall event is only influenced by the just-preceding recall event)

This result always seemed to conflict with the neural results we described in Morton et al 2013 and Morton and Polyn 2017, where we see neural category integration effects.  The interpretation of these results we pushed in these papers is that semantic information is potentially getting integrated into context.  That conflicts with the MP16 models which say “no semantics in context”!  I think in the MP17 paper we suggested that maybe when you have strongly categorized study materials, you process it differently, and you do integrate semantic information into context, because it is more salient, and more useful for organizing search.

The simulations I got done over the past few days suggest otherwise.  Some of this was re-running fits that Neal already ran, but I added one new model variant that we hadn’t examined before.  The catFR version of CMR actually has 2 kinds of semantic information: the distributional semantic vectors from Neal’s wiki-word2vec model (the wiki-vectors), and the coarser category labels.  The catFR model introduces a new way to get semantic information into the context representation, by embedding it in the feature-to-context weights.  So, when you study an item, it can retrieve up to 3 different “distributed context” representations: (1) the localist context representations from original TCM; (2) the distributional semantic vectors; (3) the category labels.  These are distinct from the “item-based semantic cuing” mechanism used in the Morton & Polyn 2016 simulations.

One idea I was wondering about:  Could it be that the distributional semantic information never gets into context, regardless of whether the category structure is weak or strong?  It could be that the distributional semantics influence recall organization through the transient “item-based semantic cuing” mechanism, and the category integration effects reflect the integration of a coarser category label.
Model 1: Pure distributed context (localist, category label, wiki-vectors), best-fit log-likelihood: -25967
Model 2: Hybrid, distrib context (localist, cat label), item-based semantic cuing (wiki-vectors), best-fit log-likelihood: -25892
Difference in logl: 75!
This is quite a substantial difference, and should be statistically reliable using any model comparison stat.  I believe the two models have the same number of parameters.