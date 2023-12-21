Welcome to the PASA_Lite wiki!

PASA_Lite provides access to PASA alignment validation and alignment assembly without requiring execution of the complete PASA pipeline. Eventually, it may support annotation refinement steps as well.


# Installing PASA_Lite

For now, installing PASA lite involves pulling the code from GitHub recursively (so submodules are included), and then running Make to build the software.

```
git clone --recursive https://github.com/PASApipeline/PASA_Lite.git

cd PASA_Lite

make
```

## Additional installation requirements:

Install the following python modules:
```
    pip install leidenalg igraph argparse
```

An installation of [samtools](https://www.htslib.org/) is also required.



# Running PASA_Lite

There are currently two steps to running PASA_Lite:

1. Alignment validation: PASA only wants to assemble transcripts that meet certain validation criteria, which include having consensus dinucleotide splice sites, minimum percent identity and minimum percent length aligned.

2. Alignment assembly: the valid subset of alignments are then assembled using the PASA alignment assembler.

These steps are detailed below.

## 1. PASA Alignment Validation

PASA alignment validation uses the PASA.alignmentValidator utility.  Usage is as follows:

```
############################################################################################################
#
#  usage: ./PASA.alignmentValidator  --genome genome.fasta 
#            --transcripts transcripts.fasta 
#                [opts] 
#                Isoquant_sampleA.gtf [Isoquant_sampleB.gtf ...] 
#
#
#
####  Options ####
#
#  Required:
#
#   --genome <string>                    : genome.fasta
#
#   --transcripts <string>               : transcript fasta files (comma-delimited if multiple)
#
#  Optional:
#
#   --CPU <int>                          : max number of concurrent threads (default: 2)
# 
#   --transcribed_is_aligned_orient      : flag, indicating strand-specific and transcripts 
#                                        already oriented accordingly.  (default, not 
#                                        trusting aligned orientation, define transcribed 
#                                        orient based on splicing patterns.)
# 
#
#   --discard_unspliced_transcripts      :flag, any unspliced transcript alignment is set to invalid.
#
#   --out_prefix <string>                : prefix for output file names (default: pasa_lite)
#
#   --min_per_id <float>                 : min average percent identity of an alignment (default: 95)
#
#   --min_percent_aligned <float>        : min percent of transcript length aligned (default: 90)
#
#  Note: As is the PASA tradition, spliced transcripts having non-consensus dinucleotide splice sites
#        are  treated as invalid.   (accepted pairs restricted to: GT-AG, GC-AG, and AT-AC)
#
#
######################################################################################################


```

>Parallelization involves each --CPU thread targeting a different genomic contig for alignment validations.

If your inputs are form another assembler like Isoquant, StringTie, or other, consider the following:

- generate your input transcript.fasta sequence using the utility available (see Miscellaneous section below).
- set '--min_per_id 0' and '--min_percent_aligned 0' to avoid using these parameters for validation. Only splice dinucleotides will be examined.

Alignment files in gtf or gff3 alignment format are analyzed and partitioned into those alignments that meet the validation criteria and those that do not, generating two output files:

```
    ${out_prefix}.valid_alignments.gtf
    ${out_prefix}.invalid_alignments.gtf
```

A companion '${out_prefix}.align_stats.tsv' file provides a summary of the parameters for each alignment and validation status. For each alignment that fails validation, an explanation is included.

  
## 2. PASA Alignment Assembly 

Using the valid alignments from above, perform alignment assembly using 'PASA.alignmentAssembler'. The full usage info is below:


```
#####################################################################
#
#  usage: ../PASA.alignmentAssembler [opts] pasa_lite.valid_alignments.gtf
#
#
#  Optional:
#
#   --CPU <int>                          : max number of concurrent threads (default: 2)
#
#   --out_prefix <string>                : prefix for output file names (default: 'pasa_lite')
#
#   --min_pct_small_shared <int>  : minimum percent of shared exon shared between two isoforms
#                                          to be joined into the same gene cluster.
#                                          min_pct = ( shared_seq_len / shorter_isoform_len) * 100
#                                          (default: 50)
#
#   --min_pct_large_shared <int>  : same as above for longer isoform length. (default: 20)
#
#
#   --debug                              : debug mode, highly verbose
#
######################################################################################################

```

The alignment assembly step operates as follows:

-  Alignments are first clustered according to exon overlap align each strand of the genome to define alignment piles.
-  Within each pile of alignments, we define clusters of alignments to assemble:
    -  if two alignments overlap and have --min_pct_small_shared and --min_pct_large_shared overlap, an edge is created to connect them in a graph.
    -  after defining all edges in the graph, Leiden clustering is performed to define clusters of alignments to target for assembly.
    -  each Leiden cluster of alignments is assembled using PASA to generate PASA alignment assemblies.

>Parallelization involves each --CPU thread targeting a different genomic contig for alignment assembly.

Once the assembly completes, there will be a single output file: '${out_prefix}.pasa_assembled_alignments.gtf'.


# Miscellaneous Utilities

## Extracting transcript fasta sequences from GTF files

Transcript fasta sequences can be extracted from the gtf files using:

```
   ${PASA_Lite_Dir}/util/gfx_alignment_to_cdna_fasta.pl pasa_lite.pasa_assembled_alignments.gtf genome_sample.fasta > pasa_lite.pasa_assembled_alignments.fasta
```

You could use this to also generate the transcript.fasta file needed for the initial alignment validation step in the case your input gtfs derive from other transcript reconstructions (eg. from Isoquant with ISO-seq data)
 
## Viewing alignment assemblies in IGV

It's possible to load the gtf file directly into IGV, but it's not very efficient for IGV to use the data in that format.  Instead, IGV will be much faster by using a tabix-indexed bed file.

To convert the gtf to bed format (and coordinate sort it), perform the following:

```
   ${PASA_Lite_Dir}/util/gtf_to_bed_format.pl pasa_lite.pasa_assembled_alignments.gtf  | \
          sort -k1,1 -k2,2g -k3,3g > pasa_lite.pasa_assembled_alignments.bed
```

and follow this with bgzip compression and tabix indexing:

```
    bgzip pasa_lite.pasa_assembled_alignments.bed
    tabix pasa_lite.pasa_assembled_alignments.bed.gz
```

Then, try loading the .bed.gz file into IGV for viewing.  Be sure to keep the .bed.gz.tbi tabix index in the same directory.



