---

[TOC]

---

In this chapter, we will introduce how to use the pipeline to perform analysis. This involves two steps: (1) To build a project (2) To submit the master script. At the end, we will use a small example to demonstrate the whole procedure. 

# Build a project

To run RNAseq, the first step is to prepare a project directory as well as project and sample-level config files, which will control the pipeline's behavior to perform the analysis. To facilitate this rather complex procedure, we provide a build script **Build_RNAseq.pl** (written in [Perl](https://www.perl.org/)) to automate all the necessary preparations.  

If we run the build script without any parameters:

```
#!bash

# show the help menu of build script
$ perl Build_RNAseq.pl
```

A help menu will be printed on the screen:

```
#!bash

Program     : Build_RNAseq.pl
Description : Build project directory and config files for running RNAseq pipeline
Version     : 0.5.0 (release 2016-11-03)
License     : LGPLv3
Contact     : Riyue Bao <rbao@uchicago.edu>

Usage: Build_RNAseq.pl -m|--metadata <metadata_table> -c|--config <pipeline_config> [OPTIONS]

Required:
 [-m|--metadata]    : Sample metadata table in tab-delimited format.
 [-c|--config]      : Pipeline configuration file in YAML format.

Optional:
 [-p|--project]     : Project title. (default: myProject)
 [-d|--projdir]     : Project output directory. (default: the current directory)
               Note : Must be full absolute path!
 [-t|--threads]     : Number of threads. (default: 1)
 [-q|--mapq]        : Filter out reads with MapQ (mapping quality) lower than this
                      threshold in the alignment. (default: 0)
 [--force]          : Include all samples and readgroup regardless of whether it
                      fails QC. (default: off)
 [--tree]           : tree executable (default: tree). Must be in system path.
               Note : Tree is a recursive directory listing program.
                      If specified, project directory structure will be printed to
                      project.tree.txt.
Developer:
 [--pipeline]       : Pipeline master script. (default: Run_RNAseq.bds)
                      This is to tell the system which pipeline to run and its
                      installation location. Set it to
                      pathTo/Run_RNAseq.bds
                      if the pipeline installation path is not in the system $PATH.
 [--local]          : Running on a single computer.
 [--ssh]            : A server farm or a bunch of desktops or servers without a
                      a workload management system.
 [--cluster]        : Running on a cluster (HPC or cloud).
               Note : If no platform options are specified, the pipeline will run -local.
 [--moab]           : Running on a MOAB/PBS cluster.
 [--pbs]            : Running on a PBS cluster.
 [--sge]            : Running on a SGE cluster.
 [-y|--retry]       : Number of times to retry a failing tasks. (default: 0; maximum: 10)
 [-l|--log]         : Log all tasks (do not delete tmp files). (default: off)
 [--bdscfg]         : BigDataScript config file. Users may provide a custom BDS config.
                      If specified, the pipeline will copy this file to BDS config in
                      the project directory.
                      If not specified, the pipeline will generate BDS config from
                      default settings.

Example:
 Build_RNAseq.pl -m DLBCrnaseq.metadata.txt -c DLBCrnaseq.pipeline.yaml -p DLBCrnaseq -d pathTo/DLBCrnaseqProj -t 4 -q 30 --force --tree pathTo/tree -cluster -sge -y 3
```

The two required input files, sample metadata table and pipeline configuration YAML file, will be described in the next chapter *Input files*.

After running with user-specified parameters and input files, the build script will generate

* A new project directory (e.g. *myProject*)
* Project and sample-level config files in the project directory (e.g. *myProject/configs/dir/files.cfg*, *myProject/configs/dir/files.yaml*)
* A shell script to launch the pipeline (e.g. *Submit_RNAseq.DLBC.sh*)

The shell script will be used to submit the master pipeline script in the next step.

# Submit master script

The master script **Run_RNAseq.bds** is written in [BigDataScript](http://pcingola.github.io/BigDataScript/) (BDS) language. It manages automated dependency-guided job submission, error detection, resubmission of failed jobs, and record pipeline progress in log files. It calls all the analysis modules and libraries, and serves as the head core of the pipeline. 

If we run the master script only with "-h" option:

[!] Please make sure *bds* program is in your system *PATH*. If not, please follow the [instructions](http://pcingola.github.io/BigDataScript/download.html) to add it.

```
#!bash

# Show the help menu of master script
$ bds Run_RNAseq.bds -h
```

A help menu will be printed on the screen:

```
#!bash

Command line options 'Run_RNAseq.bds' :
        -aligners <string ... string>  : List of aligners, separated by space. Values include [star].
        -callers <string ... string>   : List of diff expr gene analysis tools, separated by space. Values include [limmavoom].
        -projdir <string>              : Project output directory. Default: the current directory.
        -project <string>              : Project title. Default: myProject.
        -samplefile <string>           : A file containing the list of samples IDs (one sample per line).
        -samples <string ... string>   : List of sample IDs, separated by space.
```

As you may see, the master script takes in command-line arguments to specify samples, aligners, variant callers, etc. Users have the option to run the master script directly with sample/aligner/caller of interest. 

To facilitate this submission process and to allow easy reproduction of the results, we used the build script (in the previous step) to generate a shell script *Submit_RNAseq.DLBC.sh*, and we will use this shell script to submit the BDS master script. 

The content of the shell script looks like this:

[!] All strings in the command below are separated by space.

```
#!bash

#!/bin/bash

## submit job

bds  -s sge Run_ExScaliburGMD.bds -aligners star -callers featurecounts -projdir /home/ubuntu/dev/rnaseq/CRI-Workshop-Nov2016-RNAseq/pipeline/test/myProject -project myProject -samples KO01 WT01 
```

The stdout is redirected to *myProject.gmd.log.out* and the stderr messages are directed to *myProject.gmd.log.err*.

Next time, if you would like to repeat the same analysis, please delete the already existing project directory, run build script with the same parameters, and submit the master script using the generated shell script, and your analysis will be reproduced exactly as before.

[!] The reason we need to remove the already existing project directory is because due to the dependency structure of the pipeline, it will not repeat already completed steps. If we just run build and then submit master script,  no new files will be generated because the pipeline consider all steps are already finished.

To submit the master script, first we will create a screen on the machine, then within the screen, we will launch the pipeline and let it run with fully automated analysis steps.

```
#!bash

# Create a screen on your machine
$ screen -S exscalgmd

# Run the master script to launch the pipeline
$ ./Submit_ExScaliburGMD.myProject.sh

# Detach the screen
$ screen -d exscalgmd
```

Upon the submission of one master script, ExScaliburGMD will run from QC to annotated variants, collect results, and generate pipeline and project report. 

Now you may grab a coffee and enjoy some nice sunshine and lakefront views. After you come back, the results will be ready! 

# Example

In this section, we will demonstrate how to build a project using the example files and show the structure of the project directory. The example files are provided in the pipeline directory *example*.

To facilitate the build step, we provide a build shell script *Build_ExScaliburGMD.NA12878trio.sh* with all command line augments included:

```
#!bash

# Go to example directory
$ cd example/

# Show the contents of the example directory
$ ls
Build_ExScaliburGMD.NA12878trio.sh     ## Calls build script (the first step)
data                                   ## Contains the sequencing FASTQ files (input files for the pipeline)
NA12878trio.metadata.txt               ## Sample metadata table (tab-delimited) (input file for the build script)
NA12878trio.pipeline.yaml              ## Pipeline configuration YAML file (input file for the build script)
Submit_ExScaliburGMD.NA12878trio.sh    ## Calls master script (the second step)
target                                 ## Contains exome capture target BED file (input file for the pipeline)

# Show the contents of the build shell script
$ more Build_ExScaliburGMD.NA12878trio.sh
```

Here is how the build shell script looks like:

```
#!bash

## build pipeline scripts 

now=$(date +"%m-%d-%Y_%H:%M:%S")

module load exscaliburgmd/0.5.0

## script 
# BuildExScaliburGMDExe=/group/rbao/ExScaliburGMD/Build_ExScaliburGMD.pl
BuildExScaliburGMDExe=../Build_ExScaliburGMD.pl

## project info 
project=NA12878trio
metadata=NA12878trio.metadata.txt
config=NA12878trio.pipeline.yaml
projdir=$PWD/myProject

## options
threads=2
mapq=30
force="--force"
split="--split"
tree="--tree tree"

## bds 
platform="--cluster"
scheduler="--sge"
bdscfg=""
retry=0
log="--log"

## command 
echo "START" `date`
$BuildExScaliburGMDExe \
	--project $project \
	--metadata $metadata \
	--config $config \
	--projdir $projdir \
	--threads $threads \
	--mapq $mapq \
	--retry $retry \
	$force \
	$split \
	$tree \
	$platform \
	$scheduler \
	$bdscfg \
	$log \
	>& Build_ExScaliburGMD.$project.$now.log
echo "END" `date`
```

As you may see, it calls the build script **Build_ExScaliburGMD.pl** with all the specified command line options.

Now, we will build the project directory, config files and generate submission shell script:

```
#!bash

# Calls build script
$ ./Build_ExScaliburGMD.NA12878trio.sh
```

Three output files/directories will be generated:

* **Build_ExScaliburGMD.NA12878trio.log** *log file to record the commands of the build script (for reproducible analysis)*
* **myProject** *new project directory*
* **Submit_ExScaliburGMD.NA12878trio.sh** *shell script to submit the master BDS pipeline script*

The detailed structure of the project directory can be viewed in the *myProject.tree.txt* file:

```
#!bash

# View the structure and contents of the generated project directory
$ more myProject/NA12878trio.tree.txt

/group/rbao/ExScaliburGMD/example/myProject
├── archive
│   └── NA12878trio_archive
│       ├── alignment
│       ├── alignment_metrics
│       ├── configs
│       ├── project_report
│       ├── qc_reports
│       ├── variant_annotation
│       └── variant_calls
├── configs
│   ├── NA12878trio_project
│   │   ├── LCAexome.archive.yaml
│   │   ├── NA12878trio.flag.cfg
│   │   ├── NA12878trio.ivc.cfg
│   │   ├── NA12878trio.multisample.cfg
│   │   ├── NA12878trio.reference.cfg
│   │   ├── NA12878trio.report.in.yaml
│   │   ├── NA12878trio.report.out.yaml
│   │   └── NA12878trio.software.cfg
│   └── NA12878trio_samples
│       ├── NA12878
│       │   ├── NA12878.cfg
│       │   └── NA12878.SRR292250.cfg
│       ├── NA12891
│       │   ├── NA12891.cfg
│       │   └── NA12891.SRR299219.cfg
│       └── NA12892
│           ├── NA12892.cfg
│           └── NA12892.SRR299388.cfg
├── logs
│   ├── NA12878trio_multisample
│   └── NA12878trio_samples
│       ├── NA12878
│       ├── NA12891
│       └── NA12892
├── NA12878trio.bds.cfg
├── NA12878trio.metadata.txt
├── NA12878trio.tree.txt
├── report
│   └── NA12878trio_report
│       ├── aln
│       ├── annovar
│       └── fastqc
└── results
    ├── NA12878trio_multisample
    └── NA12878trio_samples
        ├── NA12878
        ├── NA12891
        └── NA12892

32 directories, 17 files
```

Here is the content of the shell submission script, which will be used to launch the pipeline:

```
#!bash

# Calls master BDS script
$ more Submit_ExScaliburGMD.NA12878trio.sh

#!/bin/bash

## set up environment

now=$(date +"%m-%d-%Y_%H:%M:%S")

. /etc/profile.d/modules.sh
module load java/1.7.0
export PATH=/data/.bds:$PATH

## submit job 

bds -c /group/rbao/ExScaliburGMD/example/myProject/NA12878trio.bds.cfg -reportHtml -reportYaml -y 0  -l  -s sge Run_ExScaliburGMD.bds -aligners bwaaln bwamem novoalign -callers freebayes gatkhc gatkug ivc mpileup platypus -projdir /group/rbao/ExScaliburGMD/example/myProject -project NA12878trio -samples NA12878 NA12891 NA12892 > Run_ExScaliburGMD.NA12878trio.$now.log.out 2> Run_ExScaliburGMD.NA12878trio.$now.log.err

```

Note that in order to run real tests, we need to change certain file names and paths in the build shell script *Build_ExScaliburGMD.NA12878trio.sh*. Please follow the instructions in our [tutorials](http://exscalibur.cri.uchicago.edu/?q=node/10) on ExScalibur website. 
