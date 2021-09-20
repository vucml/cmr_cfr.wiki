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