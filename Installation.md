# Build Xenomake

## Download Scripts
```
git clone https://github.com/Biivy/xenomake
# Move into repository
cd xenomake
```

## Create conda environment and build dependencies
```
# Create conda environment with specified requirements
conda env create -n xenomake -f environment.yaml
# Activate conda environment
conda activate xenomake
```
## Install R Dependencies
```
# activate conda environment
conda activate xenomake 
# initialize r-base
R 
# Install R packages
install.packages(c('BiocManager','Matrix','data.table','R.utils','optparse'))
BiocManager::install(c('rhdf5','AnnotationDbi','org.Hs.eg.db','org.Mm.eg.db'))
```
## Install Xengsort for Xenograft Read Sorting
see https://gitlab.com/genomeinformatics/xengsort for more information
Dependencies for xengsort are included within the environment.yaml file
```
conda activate xenomake #acivate environemnt
git clone https://gitlab.com/genomeinformatics/xengsort.git
cd xengsort  # the directory of the cloned repository
conda activate xenomake   # activate conda environment if not done already
pip install -e .
```