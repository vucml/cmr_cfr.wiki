# Stimuli
* `cmr_cfr/bin/cfr_import_pool.py` - take the original image directory from CFR, read the name, category and tag for each stimulus, and write to a CSV file. Also save images to a new directory with standard file names
* `cmr_cfr/bin/downsample_images.sh` - use ImageMagick to downsample images to 300 dpi

# Network patterns
* `cmr_cfr/jupyter/create_patterns.ipynb` - given a MAT-file with wiki2vec patterns and an HDF5 file with wiki2USE patterns, create standard patterns for use in a model network (including `loc`, `cat`, `w2v`, and `use` patterns). Also validate pattern scaling to make sure that vector and similarity patterns associate items in the same way
* `cmr_cfr_jupyter/plot_sem.ipynb` - plot network patterns and the corresponding items
