## Intro
Follow Installation Instructions for Xenomake if not done already <br>
Perform all subsequent steps within Xenomake Directory
## Dataset
Paired End Fastq Files Downsamples to 10,000 reads <br>
Taken from Medulloblastoma Visium PDX Model: https://genomemedicine.biomedcentral.com/articles/10.1186/s13073-023-01185-4 <br>
Dataset Location: https://github.com/istrope/Xenomake/tree/1.1.2/test
```
#Download Dataset
git clone https://github.com/istrope/Xenomake/tree/main/test
```
## Download Genomes
```
wget https://zenodo.org/record/8326731/files/hg38_assembly.zip
unzip hg38_assembly.zip
wget https://zenodo.org/record/8326731/files/mm10_assembly.zip
unzip mm10_assembly.zip
```
## Activate Xenomake Environment
```
conda activate xenomake
```
## Species Setup
```
python scripts/species_parser.py \
--human_ref ncbi_dataset/data/GCF_000001405.40/GCF_000001405.40_GRCh38.p14_genomic.fna \
--human_annotation ncbi_dataset/data/GCF_000001405.40/genomic.gtf \
--mouse_ref ncbi_dataset/data/GCF_000001635.27/GCF_000001635.27_GRCm39_genomic.fna \
--mouse_annotation ncbi_dataset/data/GCF_000001635.27/genomic.gtf
```
## Configuration
```
python scripts/config.py \
--repository ./ \
--r1 test/sub1.fq \
--r2 test/sub2.fq \
--outdir out \
--sample test \
--downstream False
```
## Run Pipeline
Allow time for Xengsort Indexing and STAR indexing (This is the longest part)
```
snakemake -s snakemake/main.smk --cores 8
```