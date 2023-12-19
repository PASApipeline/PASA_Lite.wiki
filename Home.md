Welcome to the PASA_Lite wiki!

PASA_Lite provides access to PASA alignment validation and alignment assembly without requiring execution of the complete PASA pipeline. Eventually, it may support annotation refinement steps as well.

# Running PASA_Lite

## PASA alignment validation

PASA alignment validation uses the PASA.alignmentValidator utility.  Usage is as follows:

```
./PASA.alignmentValidator 
GXF files: 

#####################################################################

 usage: ./PASA.alignmentValidator  --genome genome.fasta [opts] Trinity_gmap.gff3 [Cufflinks.gtf ...]


######################################################################################################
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
## 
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


