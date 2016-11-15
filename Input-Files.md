---

[TOC]

---

In the previous chapters, we introduced the build script to build a project, and the master script to launch the pipeline. The build script requires two mandatory input files, the sample metadata table and pipeline configuration file. 

Users are required to prepare these two input files. We will cover these in this chapter.

# Sample Metadata Table

The sample metadata table is a **tab-delimited text table** that contains information such as samples, libraries, readgroups, sequencing runs and FASTQ files. Each **row** represents a *unique* set of sequencing FASTQ files (R1 if single-end, R1 and R2 if paired-end; *de-multiplexed*), which must have a *unique* **readgroup** ID. 

One **sample** may have more than one sequencing libraries, and one **library** may have more than one readgroups. Each set of sequencing FASTQ files represents one unique **readgroup**. More information about samples, libraries and readgroups can be found on [GATK documentation](https://www.broadinstitute.org/gatk/guide/best-practices).

The table may be prepared using Excel or any text editor. Please note

* If preparing the table in Excel, please make sure to save it as Text (Tab-delimited) format. 

* If the table is prepared on a PC/Mac and then transferred to a Linux/Unix machine, it might contain newline characters that are not compatible with the Linux/Unix system. There are a bunch of smart ways to solve this. The most simple way is to open the table in a text editor on the Linux/Unix machine, do nothing, save the file as it is, and close it. Now you are good to go!

* Please refrain from using strange characters or spaces in any of the fields. Underscore "_" and dots "." are recommended to connect strings.

An example of the sample metadata table can be downloaded here: [NA12878trio.metadata.txt](https://bitbucket.org/cribioinformatics/exscaliburgmd/src/74fc2b83c7252c79e646c7a2c3166484f5aa4569/example/NA12878trio.metadata.txt?at=master). It is also provided in the directory *example* that comes with the pipeline installation package.

The table schema is described below.

Column | Type | Description | Required
------ | ---- | ----------- | --------
Sample | STRING | Sample ID | Y
ReadGroup | STRING | Unique readgroup ID | Y
Platform | STRING | Sequencing platform (e.g. Illumina) | Y
Flavor | STRING | Formatted string indicating the number of mates  and the read lengths *** | Y
Genome | STRING | Reference genome assembly version (e.g. hg19) | Y
Location | DIRECTORY | Path to the sequencing FASTQ files | Y
Seqfile1 | FILENAME | Basename of the R1 FASTQ file (e.g. myfile_R1.fastq.gz) | Y
Seqfile2 | FILENAME | Basename of the R2 FASTQ file (e.g. myfile_R2.fastq.gz), for paired-end reads | Y
Library | STRING | Sequencing library ID (default set to "sample ID") | N
Date | STRING | Sequencing date (e.g. 2015-03-31) | N
Lane | STRING | Sequencing lane | N
SequencingCenter | STRING | Sequencing center | N
Unit | STRING | Platform unit (e.g. run barcode) | N
Run | STRING | Sequencing run ID | N
Encoding | INTEGER | FASTQ format (Phred33 or 64) (e.g. 33 or 64) | N


*** "2x100" = paired-end 100bp reads; "1x50" = single-end 50 bp reads

# Pipeline configuration file

The pipeline configuration file is in [YAML](http://yaml.org/) format, which can be open and edit using any text editor. It contains detailed settings about how to control the pipeline's behavior. 

There are three major sections:

* **Pipeline flags**
* **Software and environmental settings**
* **Reference files**

*Under Development*