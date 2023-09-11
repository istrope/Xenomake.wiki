This is a **REQUIRED** step to initialize your implementation of the xenomake pipeline
## Description
config.py generates a .yaml file that is referenced by snakemake that defines locations of inputs, dependencies,
### Required Flags:
- **--repository**: path to cloned Xenomake Directory
- **--r1:** paired end read in fastq format <br>
- **--r2:** second paired end read <br>
- **--outdir:** name of project directory where output file will be written <br>
- **--sample:** name of sample to prepend filenames

## Optional Flags:
- **--threads**: number of cores to use<br>
- **--picard**: path to user preferred picard.jar tool<br>
- **--dropseq_tools**: path to user preferred download of dropseq tools directory<br>
- **--downstream**: performs downstream processing using scanpy (default: True) <br>
- **--genic_only**: only uses UTR and Exonic reads for umi matrix (default: True) <br>
- **--mouse_assembly**: version of mouse genome used (default: mm10) <br>
- **--human_assembly**: version of human genome used (default: hg38) <br>
- **--barcode**: list of visium barcodes (default: visium v2) <br>
- **--ambiguous**: handle multimap from "both" and "ambiguous" output reads (default: True)

## Command Line Implementation:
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

## Output Message
Prints When config.py completes successfully
```
assembly versions ['hg38', 'mm10']
downstream processing: True
ambiguous reads handling: True
cores: 8
project "downsampled" initialized, proceed to snakemake execution
```

## Example Configuration File
![config.yaml](https://github.com/istrope/Xenomake/blob/main/config.png)