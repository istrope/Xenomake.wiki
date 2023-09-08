## Overview
Below shows an example of the messages printed by Snakemake. Briefly, they give an overview of the jobs in line for execution, and print messages when a rule is being performed. This includes a few important features: <br> <br>

1. Start time <br>
2. Finish time <br>
3. Rule name <br>
4. Input files <br>
5. Output file destinations <br>
6. Wildcard values <br>
7. Additional params and log destinations <br> <br>

Snakemake will also print any standard out messages from tools performed. We have saved some of these as log files for subsequent review

## Example Output
```
Building DAG of jobs...
Using shell: /usr/bin/bash
Provided cores: 16
Rules claiming more threads will be scaled down.
Job counts:
	count	jobs
	1	DGE_Human
	1	DGE_Mouse
	1	Expression_QC
	1	Extract_Xenograft_Readnames
	1	Filter_MultiMapped_Human
	1	Filter_MultiMapped_Mouse
	1	Find_Overlap_Reads
	1	H5ad_Human
	1	H5ad_Mouse
	1	HDF5_Human
	1	HDF5_Mouse
	1	Human_Downstream
	1	Human_Xenograft_BAM_Files
	1	Make_Fastq
	1	Merge_Human
	1	Merge_Mouse
	1	Mouse_Downstream
	1	Mouse_Xenograft_BAM_Files
	1	Preprocess
	1	Remove_Overlapped_Reads
	1	STAR_Human
	1	STAR_Mouse
	1	Subset_Overlapped
	1	Xengsort_Clasify
	1	all
	1	create_tissue_file
	1	filter_mm_ambiguous
	1	filter_mm_both
	28
Select jobs to execute...

[Fri Sep  8 10:36:04 2023]
rule Preprocess:
    input: fastq/sub1.fq, fastq/sub2.fq
    output: out/treated/preprocess/unaligned_bc_umi_tagged.bam, out/treated/logs/Preprocess.summary
    log: out/treated/logs/Preprocess.log
    jobid: 6
    wildcards: OUTDIR=out, sample=treated

[Fri Sep  8 10:36:06 2023]
Finished job 6.
1 of 28 steps (4%) done
Select jobs to execute...

[Fri Sep  8 10:36:06 2023]
rule STAR_Mouse:
    input: out/treated/preprocess/unaligned_bc_umi_tagged.bam, species/mouse/star_index
    output: out/treated/mapping/mouse_Aligned.out.bam
    log: out/treated/mapping/mouse_Log.progress.out, out/treated/mapping/mouse_Log.out, out/treated/mapping/mouse_SJ.out.tab, out/treated/mapping/mouse_Log.final.out, out/treated/logs/mouse_TagGeneFunction.log
    jobid: 5
    wildcards: OUTDIR=out, sample=treated
    threads: 16
```