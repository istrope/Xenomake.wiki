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