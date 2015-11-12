Welcome to the LAST-Plus wiki! Here we have a knowledge base detailing installation and usage of LAST-Plus.

LAST+: Optimized threading for fast annotation

## Table of Contents
###### [Overview](#overview-1)
###### [Setup and Dependencies](#setup-and-dependencies-1)
###### [Running LAST-Plus](#running-last-plus-1)

## Overview

Comparative genomic research relies heavily on protein alignment to infer the metabolic potential of an organism or community. Local Alignment Search Tool LAST, uses adaptive seed lengths to gain approximately 50 times the speed of standard seed-and-extend algorithm BLAST. However, LAST is currently capable of utilizing a single CPU. Here, we present LAST+, a multi-threaded, IO optimized implementation of LAST that uses a model for algorithmic thread synchronization to allow efficient use of multiple CPU processes while requiring only 4-8GB of memory. We demonstrate that LAST+ is approximately 6-times faster than LAST using real world environmental data with > 50,000 sequences, and show that LAST+ is over 2-times faster than DIAMOND, the fastest available aligner prior to LAST+. Finally, we implement new features such as the calculation of BLAST like e-values, and tabular format outputs compatible with multiple downstream analyses tools. 

## Setup and Dependencies

LAST-Plus has the following dependencies:

make
g++
To install LAST-Plus, please follow the steps below:
* It is highly suggested to pull the source code and build rather than downloading a release as the releases may be behind the current source code.

Download the latest release or clone the github repository and skip to step 3.

Unzip the downloaded file "Last-Plus.tar.gz". This will automatically generate the directory "LAST-Plus" with an associated version number if downloaded from the releases.

Run make to compile and build the executables from the LAST-Plus root directory.

## Running LAST-Plus

The recommended usage is with the optional e-value and bit-score cutoffs, top hits and with as many threads as there are cores.

###### SUPPORTED ALIGNMENT TYPES:
* Protein - Protein (blastp): lastal+ [options] -o outputFile amino-acid-lastdb-name amino-acid-fasta-sequence-file(s)
* DNA - Protein     (blastx): lastal+ [options] -F -o outputFile amino-acid-lastdb-name DNA-fasta-sequence-file(s)
* DNA - DNA         (blastn): lastal+ [options] -o outputFile DNA-lastdb-name DNA-fasta-sequence-file(s)

###### USAGE EXAMPLE: 
* make

* ./lastdb+ [options] [reference formatted database name] [fasta-sequence-file(s)]
Prepare sequences for subsequent alignment with lastal.

* ./lastal+ -P [as many cores] -K [parsing limit for HSPs] -E [e-value cutoff] -S [score cutoff] -o [outputFile] [input file] [reference formatted database name]
Perform alignments

###### LAST+ Options

LAST+ Functionality:
* -V: Version information
* -S: Optional bit-Score cutoff value (20)
* -E: Optional e-value cutoff value (1e-06)
* -P: Optional number of threads (1)
* -K: Optional number of top hits wanted (10)
* -o: output file

Inherited LAST Functionality:
Score options (default settings):
* -r: match score   (DNA: 1, 0<Q<5:  6)
* -q: mismatch cost (DNA: 1, 0<Q<5: 18)
* -p: match/mismatch score matrix (protein-protein: BL62, DNA-protein: BL80)
* -a: gap existence cost (DNA: 7, protein: 11, 0<Q<5: 21)
* -b: gap extension cost (DNA: 1, protein:  2, 0<Q<5:  9)
* -A: insertion existence cost (a)
* -B: insertion extension cost (b)
* -c: unaligned residue pair cost (off)
* -F: frameshift cost (off)
* -x: maximum score drop for gapped alignments (max[y, e-1])
* -y: maximum score drop for gapless alignments (t*10)
* -z: maximum score drop for final gapped alignments (x)
* -d: minimum score for gapless alignments (min[e, t*ln(1000*refSize/n)])
* -e: minimum score for gapped alignments (DNA: 40, protein: 100, 0<Q<5: 180)

Cosmetic options (default settings):
* -h: show all options and their default settings
* -v: be verbose: write messages about what lastal is doing
* -f: output format: 0=tabular, 1=maf 2=BLAST-like (2)

Miscellaneous options (default settings):
* -s: strand: 0=reverse, 1=forward, 2=both (2 for DNA, 1 for protein)
* -T: type of alignment: 0=local, 1=overlap (0)
* -m: maximum initial matches per query position (10)
* -l: length threshold for initial matches (1 if -j0, else infinity)
* -n: maximum gapless alignments per query position (infinity if m=0, else m)
* -k: step-size along the query sequence (1)
* -i: query batch size (8 KiB, unless there are multiple lastdb volumes)
* -u: mask lowercase during extensions: 0=never, 1=gapless,
    2=gapless+gapped but not final, 3=always (2 if lastdb -c and Q<5, else 0)
* -w: supress repeats inside exact matches, offset by this distance or less (1000)
* -G: genetic code file
* -t: 'temperature' for calculating probabilities (1/lambda)
* -g: 'gamma' parameter for gamma-centroid and LAMA (1)
* -j: output type: 0=match counts, 1=gapless, 2=redundant gapped, 3=gapped,
                 4=column ambiguity estimates, 5=gamma-centroid, 6=LAMA (3)
* -Q: input format: 0=fasta, 1=fastq-sanger, 2=fastq-solexa, 3=fastq-illumina,
                  4=prb, 5=PSSM (0)

###### NOTE: 
In order to use LAST+, a LAST database must first be formatted using the lastdb binary and a reference database file. The lastdb binary is created inside the LAST+ root directory when make is run from within the LAST+ root directory.

###### NOTE:
LAST+ is fully supported for FASTA files, FASTQ file support is currently untested therefore it is advised to use FASTA reference databases and input files.