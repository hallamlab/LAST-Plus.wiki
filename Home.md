Welcome to the LAST-Plus wiki! Here we have a knowledge base detailing installation and usage of LAST-Plus.

LAST-Plus for scalable high-throughput short-read open reading frame prediction

## Table of Contents
###### [Overview](#overview-1)
###### [Setup and Dependencies](#setup-and-dependencies-1)
###### [Running LAST-Plus](#running-last-plus-1)

## Overview

Comparative genomic research relies heavily on protein alignment to infer the metabolic potential of an organism or community. Local Alignment Search Tool LAST, uses adaptive seed lengths to gain approximately 50 times the speed of standard seed-and-extend algorithm BLAST. However, LAST is currently capable of utilizing a single CPU. Here, we present LAST+, a multi-threaded, IO optimized implementation of LAST that uses a model for algorithmic thread synchronization to allow efficient use of multiple CPU processes while requiring only 4-8GB of memory. We demonstrate that LAST+ is approximately 6-times faster than LAST using real world environmental data with > 50,000$ sequences, and show that LAST+ is over 2-times faster than DIAMOND, the fastest available aligner prior to LAST+. Finally, we implement new features such as the calculation of BLAST like e-values, and tabular format outputs compatible with multiple downstream analyses tools. 

## Setup and Dependencies

LAST-Plus has the following dependencies:

make
gcc
To install LAST-PLus, please follow the steps below:

Download the latest release or clone the github repository and skip to step 3.

Unzip the downloaded file "Last-Plus.tar.gz". This will automatically generate the directory "LAST-Plus" with an associated version number if downloaded from the releases.

Run make to compile and build the executables from the LAST-Plus root directory.

## Running LAST-Plus

USAGE: ./FGS+ -s [seq_file_name] -m [max_mem_use] -o [output_file_name] -w [1 or 0] -t [train_file_name] -p [thread_num] -e [1 or 0] -d [1 or 0]

INFO: FragGeneScan will only output the amino acid files by default. To obtain the gene coordinate information set -e to 1 and for the DNA files set -d to 1
