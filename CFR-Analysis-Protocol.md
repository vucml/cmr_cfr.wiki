# Analysis on local machine

## Install scripts

* `conda create -n cfr python=3.8`
* `conda activate cfr`
* `git clone git@github.com:vucml/cmr_cfr.git`
* `cd cmr_cfr`
* `pip install -e .`
* `pip install jupyterlab`
* `pip install -m ipykernel install --user --name cfr`

## Launch Jupyter
* `. .profile`
* `jupyter lab &`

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

### Create vectors


