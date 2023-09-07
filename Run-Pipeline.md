
# Initialize Xenomake Project

## Add Species Information:
This is a **REQUIRED** step to initialize your implementation of the xenomake pipeline
### Description
species_parser.py links all inputs in a new directory structure that is then easily referenced by snakemake
### Dataset Locations
We have included Genome Assemblies/Annotations, STAR index files, and Xengsort index files at https://zenodo.org/record/8250705 <br> 
Different assembly versions be found at: https://www.ncbi.nlm.nih.gov/datasets/genome/ 


### Required Flags: 
**--mouse_ref:** Mouse Reference Assembly in fasta format<br>
**--human_ref:** Human Reference Assembly in fasta format<br>
**--mouse_annotation:** Mouse Genome Annotation File in gtf format<br>
**--human_annotation:** Human Genome Annotation File in gtf format<br>
### Optional Flags:
Including optional flags for indices will skip parts in the pipeline such as *STAR --runMode CreateIndex* and *xengsort index*<br>
These two rules can be time costly and if these files are already generated, it doesn't need to be done again. <br> <br>
**--human_index:** STAR index directory for human genome reference<br>
**--mouse_index:** STAR index directory for mouse genome reference<br>
**--xengsort_index:** Xengsort Index output to be used in xengsort classify step
### Command Line Implementation:
```
# Print Help Function Call
python scripts/species_parser.py --help

# Create species folder 
python <reop_dir>/scripts/species_parser.py \
--mouse_ref <mouse_reference_assembly.fa> \
--human_ref <human_reference_assemble.fa> \
--mouse_annotation <mouse_annotation.gtf> \
--human_annotaion <human_annotation.gtf> \
```
### Output Directory Structure
├─ species<br>
│   ├── xengsort_index/<br>
**│   ├── human**<br>
│   │   ├── genome.fa<br>
│   │   ├── annotation.gtf<br>
│   │   ├── star_index/<br>
**│   ├── mouse**<br>
│   │   ├── genome.fa<br>
│   │   ├── annotation.gtf<br>
│   │   ├── star_index/<br>

## Create Configuration File:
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
Default location included in <xenomake_dir>/tools<br>
*Tool Availability*: https://github.com/broadinstitute/Drop-seq and https://broadinstitute.github.io/picard/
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

### Example config.yaml file
![alt text](https://github.com/Biivy/xenomake/blob/main/yaml.png)

# Run Snakemake Pipeline
Read the Project Setup (https://github.com/Biivy/xenomake/wiki/Project-Setup) before trying to run the pipeline
### Snakemake Usage
```
# Dry Run
snakemake -s <source_dir>/snakemake/main.smk -n --cores 4
# Initialize Xenomake Pipeline (species dir and config.yaml need to be created)
snakemake -s <source_dir>/snakemake/main.smk --cores <n_threads> --keep-going
```