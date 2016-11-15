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
*Under Development*