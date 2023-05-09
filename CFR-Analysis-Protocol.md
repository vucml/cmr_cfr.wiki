# Installation


## Install on local machine


### Install scripts

* `conda create -n cfr python=3.10`
* `conda activate cfr`
* `git clone git@github.com:vucml/cmr_cfr.git`
* `cd cmr_cfr`
* `pip install -e .`
* `pip install jupyterlab`
* `pip install -m ipykernel install --user --name cfr`


### Launch Jupyter

* `. .profile` - edit this to set the paths to results, figures, and model fits
* `jupyter lab &`


# Analysis


## Create distributed semantic model


### Extract Wikipedia text

Most articles are taken from an archive saved just before the experiment was run:
* Download Wikipedia dump archived on 2008-01-03 (data were collected between 2008-03-17 and 2009-08-07)
* `conda create -n wikiextractor python=3.7` (installation failed when using python 3.8, so using a different environment here)
* `conda activate wikiextractor`
* `pip install wikiextractor`
* `wikiextractor -o ~/Dropbox/data/wikipedia/text/2008-01-03/ ~/Dropbox/data/wikipedia/dumps/enwiki-20080103-pages-articles.xml`

A few articles from the 2008 version didn't match the item well and were taken from the 2015-02-19 version instead:
* Download Wikipedia dump archived on 2015-02-19
* `wikiextractor -o ~/Dropbox/data/wikipedia/text/2015-02-19/ ~/Dropbox/data/wikipedia/dumps/enwiki-20150219-pages-articles.xml`


### Get text for each item

Install yet another environment to avoid dependency issues:
* `conda create -n cfr_use python=3.8`
* `conda activate cfr_use`
* `pip install wikivector`

Get text for the 2008 version:
* `wiki_header ~/Dropbox/data/wikipedia/text/2008-01-03`
* `wiki_check_map ~/Dropbox/data/wikipedia/text/2008-01-03/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/item_map.csv`
* `export_articles ~/Dropbox/data/wikipedia/text/2008-01-03/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/item_map.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles`
* `wiki_remove_tags ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles_edited`

Get text for the 2015 version and copy just the improved articles:
* `wiki_header ~/Dropbox/data/wikipedia/text/2015-02-19`
* `wiki_check_map ~/Dropbox/data/wikipedia/text/2015-02-19/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/item_map.csv`
* `export_articles ~/Dropbox/data/wikipedia/text/2015-02-19/header.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/item_map.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/articles`
* `cp ~/Dropbox/work/cmr_cfr/cfr/wiki2use/cfr_2015/articles/{BIG\ BEN,GATEWAY\ ARCH,WASHINGTON\ SQUARE\ ARCH,SUPREME\ COURT}.txt ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles_edited`


### Create model weight patterns

* `embed_articles ~/Dropbox/work/cmr_cfr/cfr/wiki2use/item_map.csv ~/Dropbox/work/cmr_cfr/cfr/wiki2use/articles_edited ~/Dropbox/work/cmr_cfr/cfr/wiki2use/vectors.hdf5`
* Run `cmr_cfr/jupyter/create_patterns.ipynb` to generate `~/Dropbox/work/cmr_cfr/cfr/cfr_patterns.hdf5`
* Run `cmr_cfr/jupyter/plot_schematic.ipynb` to generate a schematic illustrating the different components of context
* Run `cmr_cfr/jupyter/plot_sem.ipynb` to create plots illustrating the semantic similarity model and sample weight matrices


## Simulation analysis 1 (components of context)

* Print commands to run parameter searches for the 7 model variants
  * `cfr-plan-fit-cmr loc,cat,use,loc-cat,loc-use,cat-use,loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -t 0.000010 -n 5 -j 68 -r 50`
* Run cross-validation for model comparison purposes
  * `cfr-plan-xval-cmr loc,cat,use,loc-cat,loc-use,cat-use,loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -t 0.000010 -k session -n 5 -j 68`
* Make HTML reports for the fits
  * `cfr-plot-fit ~/work/cmr_cfr/cfr/cfr_eeg_mixed.csv ~/work/cmr_cfr/cfr/cfr_patterns.hdf5 ~/work/cmr_cfr/cfr/fits/v5/cmrs_fcf-loc`
* Plot fitted behavior
  * Run `cmr_cfr/jupyter/plot_model_fit_sim1.ipynb`
* Plot model comparison
  * Run `cmr_cfr/jupyter/plot_model_comp_sim1.ipynb`


## Simulation analysis 2 (context updating)

* Context updating rate (beta) can vary between sublayers of context
  * `cfr-plan-fit-cmr loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -r 50`
  * `cfr-plan-xval-cmr loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -k session`
* All combinations of restricted beta parameters for the distributed sublayers
  * `cfr_restricted_models` - print all restricted models
  * `cfr-plan-fit-cmr loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -r 50 -f B_enc_cat=1,B_enc_use=1,B_enc_cat=1-B_enc_use=1,B_rec_cat=1,B_rec_use=1,B_rec_cat=1-B_rec_use=1,B_enc_cat=1-B_rec_cat=1-B_rec_use=1,B_enc_use=1-B_rec_cat=1-B_rec_use=1,B_enc_cat=1-B_enc_use=1-B_rec_cat=1-B_rec_use=1`
  * `cfr-plan-xval-cmr loc-cat-use none ~/work/cmr_cfr/cfr/fits/v5 --sublayers -p B_enc-B_rec -n 5 -j 68 -t 0.000010 -k session -f B_enc_cat=1,B_enc_use=1,B_enc_cat=1-B_enc_use=1,B_rec_cat=1,B_rec_use=1,B_rec_cat=1-B_rec_use=1,B_enc_cat=1-B_rec_cat=1-B_rec_use=1,B_enc_use=1-B_rec_cat=1-B_rec_use=1,B_enc_cat=1-B_enc_use=1-B_rec_cat=1-B_rec_use=1`
* The MP16 model (context only has localist units, but item-item associations can influence recall)
  * `cfr-plan-fit-cmr loc cat-use ~/work/cmr_cfr/cfr/fits/v5 --sublayers -n 5 -j 68 -t 0.000010 -r 50`
  * `cfr-plan-xval-cmr loc cat-use ~/work/cmr_cfr/cfr/fits/v5 --sublayers -n 5 -j 68 -t 0.000010 -k session`

## Simulation analysis 3 (decoding)

* Classification
  * Aperture-format pattern MAT-files were exported to a simpler pair of files, `sub-XXX_events.csv` and `sub-XXX_pattern.txt`. The CSV file can then be read into a Pandas DataFrame and the text file can be read into a numpy array. I don't know what script I used to do this. But it would have involved loading each pattern, using something like `get_dim(pat.dim, 'ev')` to get the events, converting to Psifr format, and writing them out. Saving the pattern would just involve accessing the pattern using something like `get_pattern(pat)` and writing using the Matlab save function.
  * EEG pattern classification cross-validation to get classifier evidence for each category on each trial:
    * `cfr_decode_eeg.py ~/Dropbox/work/cmr_cfr/cfr/eeg/study_patterns/export ~/Dropbox/work/cmr_cfr/cfr/eeg/decode/logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`
  * Context pattern classification based on USE sublayer (including the same events included in the EEG data):
    * `cfr_decode_context.py ~/Dropbox/work/cmr_cfr/cfr/cfr_eeg_mixed.csv ~/Dropbox/work/cmr_cfr/cfr/cfr_patterns.hdf5 ~/Dropbox/work/cmr_cfr/cfr/fits/v5/cmrs_fcf-loc-cat-use_sl-B_enc-B_rec_fix-B_rec_cat1-B_rec_use1 ~/Dropbox/work/cmr_cfr/cfr/eeg/decode/logreg_pmvpa_r10/ use logreg_pmvpa_r10 -n 4 -l range -c plogreg -C 0.1`

* Classification statistics
  * `jupyter/plot_class_context.ipynb`
  * `jupyter/plot_class_eeg.ipynb`
