---

[TOC]

---

The RNAseq pipeline is designed in highly modulated architecture, with dependencies precisely configured in between tasks. Functions/tasks can be easily added, modified, and removed if necessary without touching other parts of the pipeline. 

The RNAseq pipeline is under active development and maintained for long-term use.

# Architecture Overview

The pipeline contains 

* **Build_RNAseq.pl** project build script
* **Run_RNAseq.bds** pipeline master BDS script
* **module** Major analysis modules
* **lib** pipeline library BDS scripts
* **lib/perl5** perl5 modules called by the build script
* **util** pipeline utility script

The structure of the installation directory is shown below (*test* folder not shown).

```
#!bash

pipelines
├── Build_RNAseq.pl
├── contributors.txt
├── lib
│   ├── bedtools.bds
│   ├── checkbam.bds
│   ├── checkqc.bds
│   ├── fastqc.bds
│   ├── featurecounts.bds
│   ├── getmem.bds
│   ├── java.bds
│   ├── perl5
│   │   └── RNAseq
│   │       ├── BuildPipelineJob.pm
│   │       ├── BuildProjCfg.pm
│   │       ├── BuildProjDir.pm
│   │       ├── BuildProject.pm
│   │       ├── BuildSampleCfg.pm
│   │       ├── CheckMetadata.pm
│   │       ├── GetOpt.pm
│   │       ├── ParseMetadata.pm
│   │       ├── PrintBDScfg.pm
│   │       ├── PrintFlag.pm
│   │       ├── PrintMenu.pm
│   │       ├── PrintMultiSample.pm
│   │       ├── PrintReadgroup.pm
│   │       ├── PrintReference.pm
│   │       ├── PrintSample.pm
│   │       ├── PrintSoftware.pm
│   │       ├── SampleList.pm
│   │       ├── SetBDSenv.pm
│   │       └── Util.pm
│   ├── picard.bds
│   ├── print.bds
│   ├── rgmap.bds
│   ├── rseqc.bds
│   ├── sambamba.bds
│   ├── samtools.bds
│   ├── star.bds
│   └── trimmomatic.bds
├── LICENSE
├── module
│   ├── Run_Alignment.bds
│   ├── Run_PreProcessing.bds
│   ├── Run_QualityControl.bds
│   ├── Run_ReadCountMulti.bds
│   ├── Run_ReadCountSingle.bds
│   └── Run_RNAseqMetrics.bds
├── README.md
├── Run_RNAseq.bds
├── test
│   ├── Build_RNAseq.DLBC.sh
│   ├── data
│   │   ├── KO01.test.fastq.gz
│   │   ├── KO02.test.fastq.gz
│   │   ├── KO03.test.fastq.gz
│   │   ├── WT01.test.fastq.gz
│   │   ├── WT02.test.fastq.gz
│   │   └── WT03.test.fastq.gz
│   ├── DLBC.metadata.txt
│   └── DLBC.pipeline.yaml
└── util
    ├── Check_QC.pl
    └── run_multiqc.sh
```

# Description

## Build_RNAseq.pl

This is the build script to generate a project directory, config files as well as a shell script to submit the master BDS script. For more information, please go to chapter [Build](to be updated).

## Run_RNAseq.bds

This is the master BDS script to launch the pipeline. For more information, please go to chapter [Build](to be updated). The master script calls each analysis module to run the analysis.

## module

The **module** directory contains all the main analysis modules. Each module calls specific library BDS script to run the tasks. An overview figure of all the modules is shown in the chapter [Home](to be updated) as **module 1 through 5**.

```
#!bash

Run_QualityControl.bds         ## *Module 1* Raw reads quality control and collect QC metrics 
Run_PreProcessing.bds          ## *Module 2* Clip adapters, merge 3' overlapping mates (if paired-end) 
Run_Alignment.bds              ## *Module 3* Align reads to the reference genome for each readgroup and merge by sample 
Run_ReadCountSingle.bds        ## *Module 4* Quantify transcript abundance
Run_RNAseqMetrics.bds          ## *Module 5* Collect RNAseq and alignment metrics to assess sample and analysis quality 

```

## lib

The **lib** directory contains all the library BDS scripts. An overview figure of all the tasks performed by these lib scripts is shown in the chapter [Home](https://bitbucket.org/cribioinformatics/exscaliburgmd/wiki/Home) as dashed boxes under main modules.

```
#!bash

bedtools.bds         ## Collect genome-wide read coverage metrics
checkbam.bds         ## Check if BAM file is intact
checkqc.bds          ## Check if read QC is good
fastqc.bds           ## Run FastQC to produce read quality reports
featurecounts.bds    ## Run featureCounts to collect transcript abundance
getmem.bds           ## Specify memory usage 
java.bds             ## Specify java options
picard.bds           ## Run Picard tools to collect RNAseq metrics and other utilities
print.bds            ## Specify print options 
rgmap.bds            ## Map read group to sample/library
rseqc.bds            ## Run RSeQC to collect RNAseq metrics
sambamba.bds         ## Run Sambamba to process BAM/SAM files
samtools.bds         ## Run Samtools to process BAM/SAM files
star.bds             ## Run STAR to map reads to the reference genome
trimmomatic.bds      ## Run Trimmomatic to trim/filter reads and other preprocessing analysis
```

## lib/perl5

The **lib/perl5** directory contains the Perl 5 modules called by the build script (Chapter [Build](to be updated).

```
#!bash

RNAseq/BuildPipelineJob.pm
RNAseq/BuildProjCfg.pm
RNAseq/BuildProjDir.pm
RNAseq/BuildProject.pm
RNAseq/BuildSampleCfg.pm
RNAseq/CheckMetadata.pm
RNAseq/GetOpt.pm
RNAseq/ParseMetadata.pm
RNAseq/PrintBDScfg.pm
RNAseq/PrintFlag.pm
RNAseq/PrintMenu.pm
RNAseq/PrintMultiSample.pm
RNAseq/PrintReadgroup.pm
RNAseq/PrintReference.pm
RNAseq/PrintSample.pm
RNAseq/PrintSoftware.pm
RNAseq/SampleList.pm
RNAseq/SetBDSenv.pm
RNAseq/Util.pm
```

## util

The **util** directory contains utility scripts used by the pipeline. They are called by module or library BDS scripts.

```
#!bash

Check_QC.pl
run_multiqc.sh
```

A help menu can be printed if running the programs without any parameters.

**Check_QC.pl**

```
#!bash

$ Check_QC.pl

Usage: 
 Check_QC.pl -f|--file <fastqc.zip> -rg|--readgroup <rgid> -s|--sample <sample> 
            -o|--outputdir <output_directory> -m|--metrics <qc_thresholds>

Output: 
 One QC summary table will be generated: 
 [sample.qc_summary.tsv] QC metrics of all readgroups

 One QC flag table will be generated: 
 [sample.qc_flag.tsv] QC flags (FAIL or PASS) of readgroups and sample

Options:
 [-f|--file]      : Fastqc zip file. R1 and R2 separated by [:], and readgroups separated by [,].
              Note: Must be double-quoted ( -f "file1:file2,file3:file4,...").
 [-rg|--readgroup]: Readgroup ID for each (pair of) read file. Separated by [,].
              Note: When using this script in pipelines, make sure the readgroup id is consistent with metadata table.
 [-s|--sample]    : Sample ID. 
              Note: When using this script in pipelines, make sure the sample id is consistent with metadata table.
 [-o|--outputdir] : Output directory.
 [-m|--metrics]   : QC thresholds to determine whether R1/R2 reads pass or fail. 
                    Multiple thresholds are separated by [,] (no space allowed!).
                    Format is  
                    QUAL:30:50 [ 50% of the bases have <30 quality (Lower Quartile) ]
                    NFD:0:10 [ NFD is between 0 and 10 ]
                    GC:40:60 [ average GC content is between 40% and 60% ]
                    N:0.0:0.1 [ total N content is between 0.0 and 0.1 ]
                    DUP:0:60 [ total duplicate percentage is between 0% and 60% ]
              Note: Must be double-quoted ( -m "QUAL:30:50,NFD:10:30" ).

Metrics:
 QUAL (Per base quality)
 NFD (Nucleotide frequency distortion, sum of the variance in nucleotide frequency across A,T,G,C)
 GC (Average GC content)
 N (Total N content)
 DUP (Total duplicate percentage)

Example: 
Check_QC.pl -f "../myProject/results/LCAexome_samples/father_SRR504517/qc_reports/father_SRR504517_2_fastqc.zip: \
 ../myProject/results/LCAexome_samples/father_SRR504517/qc_reports/father_SRR504517_1_fastqc.zip" \
 -rg father_SRR504517 \
 -s father_SRR504517 \
 -o ./ \
 -m "QUAL:30:50,NFD:0:10,GC:40:60,N:0:2,DUP:0:30"

```
