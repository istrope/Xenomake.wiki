
# Step 1: Species Setup

Check Output Structure: https://github.com/istrope/Xenomake/wiki/Species-Output

## Step 2: Project Configuration:
This is a **REQUIRED** step to initialize your implementation of the xenomake pipeline
### Description
config.py generates a .yaml file that is referenced by snakemake that defines locations of inputs, dependencies,
### Required Flags:
**--repository**: path to cloned Xenomake Directory
**--r1:** paired end read in fastq format <br>
**--r2:** second paired end read <br>
**--outdir:** name of project directory where output file will be written <br>
**--sample:** name of sample to prepend filenames

### Optional Flags:
**--threads**: number of cores to use<br>
**--picard**: path to user preferred picard.jar tool<br>
**--dropseq_tools**: path to user preferred download of dropseq tools directory<br>
**--downstream**: performs downstream processing using scanpy (default: True) <br>
**--genic_only**: only uses UTR and Exonic reads for umi matrix (default: True) <br>
**--mouse_assembly**: version of mouse genome used (default: mm10) <br>
**--human_assembly**: version of human genome used (default: hg38) <br>
**--barcode**: list of visium barcodes (default: visium v2) <br>
**--ambiguous**: handle multimap from "both" and "ambiguous" output reads (default: True)

#### Command Line Implementation:
```
# Print Help Function Call
python scripts/config.py --help

# Create config.yaml 
python <reop_dir>/scripts/config.py \
--repository <path_to_Xenomake_dir>
--r1 <sample_R1.fastq.gz> \
--r2 <sample_R2.fastq.gz> \
--outdir <dir_name> \
--sample <sample_name> \
--threads <n_threads>
```
Check Output: https://github.com/istrope/Xenomake/wiki/Config-Output
# Run Snakemake Pipeline
## Snakemake
Xenomake uses the Snakemake workflow management system to create reproducible and scalable data analyses <br>
To get an understanding of snakemake, please visit: https://snakemake.github.io/ <br>
For additional information, read Snakemake's paper https://doi.org/10.12688/f1000research.29032.1

## Dry Run
It is recommended to first execute a dry-run with flag **-n**, Snakemake will only show the execution plan instead of performing steps. <br>
### Requirements: <br>
**-s**: snakemake file containing final target files <br>
by default, snakemake searches for a Snakemake.smk file, but for Xenomake the target files are contained within main.smk <br>
**-n**: Dry-Run showing the workflow <br>
**--cores**: Number of cores to run Xenomake workflow with (**required**)
```
# Dry Run
snakemake -s <source_dir>/snakemake/main.smk -n --cores 8
```
## Execute Xenomake Workflow
note: species directory and config.yaml need to be created from previous steps <br>
### Flags
**-s**: Snakemake target file <br>
**--cores**: number of cores used for execution <br>
**--keep-going**: Snakemake flag that will continue the workflow when possible if a single job fails but is not required for subsequent steps
```
snakemake -s <source_dir>/snakemake/main.smk --cores <n_threads> --keep-going
```
Please check output structure and file summaries: https://github.com/istrope/Xenomake/wiki/Pipeline-Output