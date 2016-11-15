# What is BigDataScript RNAseq pipeline?

BDS RNAseq pipeline is designed to automate RNAseq analysis from raw sequencing files to transcript quantification. It is part of the [AMIA 2016 Workshop](https://amia2016.zerista.com/event/member/287281) together with other workshop sessions. The pipeline was developed by the [Center for Research Informatics (CRI) bioinformatics core](http://cri.uchicago.edu/?page_id=1185) at the University of Chicago.

# Pipeline Overview

![GitHub Logo](https://github.com/cribioinfo/CRI-Workshop-AMIA-2016-RNAseq/blob/master/notebook_ext/ipynb_data/assets/Figure29.png)

## System

* Linux/Unix
* Local computers, HPC and cloud environments

## Implementation

* [BigDataScript](http://pcingola.github.io/BigDataScript/) *Scripting language for data pipelines*
* [Perl](https://www.perl.org/) *Utilities*

## Sequencing Platform

* Illumina

## Genome

* *Homo sapiens* genome assembly GRCh38 and [GENCODE gene annotation](https://www.gencodegenes.org/)

## Aligners

* [STAR](https://github.com/alexdobin/STAR)

## Read quantification

* [featureCounts](http://bioinf.wehi.edu.au/featureCounts/)

# Chapters

In the next few chapters, we will describe 

* How to prepare the environment (perquisites)
* How to download/install the pipeline
* How to build a project
* The pipeline architecture (modules libraries configs and utilities)
* Input/Output files
* Project/Pipeline reports

While explaining the codes, the following symbols are used

* "#" *indicates comments*
* "$" *indicates command line prompt*

# Contact

Riyue Bao, Ph.D. Center for Research Informatics, Biological Sciences Division. The University of Chicago.

<rbao AT uchicago DOT edu>
