---

[TOC]

---

The pipeline runs through the entire whole exome analysis and generates lots of output files. To facilitate exploration of the results, the pipeline collects major result and report files and place them to the **archive** folder of the project directory. In addition, it generates a compressed **myProject.archive.tar.gz** file of the archive folder (BAM files not included due to very large file size). Users may use any FTP client or *scp* command to download/transfer the files to their own computer.

# File Archive

Five major types of files/directories will be collected:

* **alignment_metrics** Alignment metrics files (GC content, insert size (if paired-end), mapping percentage, etc.)
* **alignments** Alignment BAM and index files
* **configs** Project and sample-level config files
* **qc_reports** Raw reads quality control reports
* **variant_calls** Variant call VCF files
* **variant_annotation** Annotated variant files
* **reports** Project data analysis report files (as the input to view results interactively in [ExScaliburViz](https://bitbucket.org/cribioinformatics/exscaliburviz))

The pipeline uses a *utility* script **Collect_Results.pl** to collect the result and report files.


```
#!bash

## Collect results and reports
$ Collect_Results.pl

Program: Collect_Results.pl
Description: Collect project config and result files into archive directory
Version: 1.0.0 (release 2015-03-10)
Contact: Riyue Bao <rbao@uchicago.edu>

Usage: Collect_Results.pl -f|--file <yaml> [OPTIONS]

Required:
 [-f|--file]      : YAML file with information of file names and paths to be collected.
                    Default is alignment BAM and variant VCF and annotation files will be 
                    moved due to their large size, and other files will be copied. 
                    You may specify which files to be copied or moved in the YAML file. 
             Note : Upon "copy", the original copy of the file will stay intact.
             Note : Upon "move", the file will be removed from the original location.

Optional: 
 [-t|--tar]       : Generate a tar.gz file from the output archive directory (alignment
                    files excluded). Default is off.
 [-o|--output]    : Output file prefix. Default is "myProject". Will be use to name the 
                    tar.gz file "myProject.slim.tar.gz" if --tar is on.
             Note : "slim" indicates the tar.gz file does not include alignment files.                     
 [-r|--reverse]   : Reverse the collection procedure and move all files back to their 
                    original location. Use this option with extra caution!
             Note : The original directory where the file comes from must stay intact, 
                    as well as all parental directories.                    

Example: 
 Collect_Results.pl -f LCAexome.archive.yaml -t -o LCAexomeProj/archive/LCAexome_archive

Note:
 The script does not generate new directories or files. All necessary read and write directories 
 must be present prior to running the code.
```

# File List

The script takes a [YAML](http://yaml.org/) file **myProject.archive.yaml** that lists all the files to be collected. Note that this YAML file is generated automatically by the build script at the beginning of the project (together with other project and sample-level config files).

The file contains four types of information:

* **Action** whether to move or copy the original file/directory
* **From** the location of the original file/directory
* **To** the destination of (the copy of) the original file/directory in the *archive* folder
* **Type** Is this a file or a directory

An example of the archive YAML file is shown below.


```
#!yaml

---
data:
  -
    alignment_metrics:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12878/alignment_metrics
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment_metrics
        type: dir
    alignments:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12878/alignment/NA12878.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12878.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12878/alignment/NA12878.bwamem.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12878.bwamem.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12878/alignment/NA12878.novoalign.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12878.novoalign.merged.dedup.realn.recal.loci.callable.bed
        type: file
    configs:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/configs
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/configs
        type: dir
    qc_reports:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12878/qc_reports
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports
        type: dir
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12878/NA12878.qc_summary.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12878.qc_summary.tsv
        type: file
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12878/NA12878.qc_flag.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12878.qc_flag.tsv
        type: file
    sample: NA12878
    variant_annotation:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        type: file
    variant_calls:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        type: file
  -
    alignment_metrics:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12891/alignment_metrics
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment_metrics
        type: dir
    alignments:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12891/alignment/NA12891.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12891.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12891/alignment/NA12891.bwamem.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12891.bwamem.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12891/alignment/NA12891.novoalign.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12891.novoalign.merged.dedup.realn.recal.loci.callable.bed
        type: file
    configs:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/configs
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/configs
        type: dir
    qc_reports:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12891/qc_reports
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports
        type: dir
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12891/NA12891.qc_summary.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12891.qc_summary.tsv
        type: file
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12891/NA12891.qc_flag.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12891.qc_flag.tsv
        type: file
    sample: NA12891
    variant_annotation:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        type: file
    variant_calls:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        type: file
  -
    alignment_metrics:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12892/alignment_metrics
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment_metrics
        type: dir
    alignments:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12892/alignment/NA12892.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12892.bwaaln.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12892/alignment/NA12892.bwamem.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12892.bwamem.merged.dedup.realn.recal.loci.callable.bed
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/NA12878trio_samples/NA12892/alignment/NA12892.novoalign.merged.dedup.realn.recal.loci.callable.bed
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/alignment/NA12892.novoalign.merged.dedup.realn.recal.loci.callable.bed
        type: file
    configs:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/configs
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/configs
        type: dir
    qc_reports:
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12892/qc_reports
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports
        type: dir
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12892/NA12892.qc_summary.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12892.qc_summary.tsv
        type: file
      -
        action: copy
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_samples/NA12892/NA12892.qc_flag.tsv
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/qc_reports/NA12892.qc_flag.tsv
        type: file
    sample: NA12892
    variant_annotation:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.anno.exonic.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.txt
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.anno.exonic.txt
        type: file
    variant_calls:
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwaaln.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.bwamem.platypus.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.freebayes.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkhc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.gatkug.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.ivc.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.mpileup.flt.vcf.idx
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf
        type: file
      -
        action: move
        from: /group/rbao/ExScaliburGMD/example/myProject/results/NA12878trio_multisample/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        to: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive/variant_calls/NA12878trio.novoalign.platypus.flt.vcf.idx
        type: file
directory: /group/rbao/ExScaliburGMD/example/myProject/archive/NA12878trio_archive
project: NA12878trio
```




