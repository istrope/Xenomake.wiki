## Add Species Information:
```
# Print Help Function Call
python <repo_dir>/scripts/species_parser.py --help

# Create species folder 
python <reop_dir>/scripts/species_parser.py \
--mouse_ref <mouse_reference_assembly.fa> \
--human_ref <human_reference_assemble.fa> \
--mouse_annotation <mouse_annotation.gtf> \
--human_annotaion <human_annotation.gtf> \
```


## Create Configuration File:
```
# Print Help Function Call
python <repo_dir>/scripts/config.py --help

# Create config.yaml 
python <reop_dir>/scripts/config.py \
--repository <path_to_Xenomake_dir>
--r1 <sample_R1.fastq.gz> \
--r2 <sample_R2.fastq.gz> \
--outdir <dir_name> \
--sample <sample_name> \
--threads <n_threads>
```


## Run Snakemake Pipeline
```
# Dry Run
snakemake -s <repo_dir>/snakemake/main.smk -n --cores 8
# Initialize Xenomake Pipeline (species dir and config.yaml need to be created)
snakemake -s <repo_dir>/snakemake/main.smk --cores <n_threads> --keep-going
```