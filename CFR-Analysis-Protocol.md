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

* Download Wikipedia dump archived on 2008-01-03 (data were collected between 2008-03-17 and 2009-08-07)
* `conda create -n wikiextractor python=3.7` (installation failed when using python 3.8, so using a different environment here)
* `conda activate wikiextractor`
* `pip install wikiextractor`

