RetroSeq is a tool for discovery and genotyping of transposable element variants (TEVs) (also known as mobile element insertions) from next-gen sequencing reads aligned to a reference genome in [BAM](http://samtools.sourceforge.net) format. The goal is to call TEVs that are not present in the reference genome but present in the sample that has been sequenced (Ref-). It should be noted that RetroSeq can be used to locate any class of viral insertion in any species where whole-genome sequencing data with a suitable reference genome is available.

If you want to find if a transposable element that is present in the reference genome is not found in your sample (a deletion in structural variation terminology), then you should use a structural variation deletion caller such as [Breakdancer](http://www.nature.com/nmeth/journal/v6/n9/abs/nmeth.1363.html).

RetroSeq is a two phase process, the first being the read pair discovery phase where discorandant mate pairs are detected and assigned to a TE class (Alu, SINE, LINE, etc.) by using either the annotated TE elements in the reference and/or aligned with [Exonerate](http://www.ebi.ac.uk/~guy/exonerate/) to the supplied library of viral sequences.

## Software Requirements

RetroSeq requires that [samtools](http://samtools.sourceforge.net), [windowBED](http://code.google.com/p/bedtools/), and optionally [Exonerate](http://www.ebi.ac.uk/~guy/exonerate/) are in the path. It will check for these and verify the version is sufficiently recent.

NOTE: RetroSeq has been primarily tested on BAM files produced by [MAQ](http://maq.sourceforge.net/) and [BWA](http://bio-bwa.sourceforge.net/)

## 1 Discovery Phase
The goal here is to pass through the BAM and identify discordant read pairs that might support a TE insertion. You can either supply a tab delimited file specifying a set of TE types (e.g. Alu, LINE etc.) and the corresponding BED file of locations where these are in the reference genome (-refTEs parameter). Alternatively, you can provide a tab delimited file specifying a set of viral/TE types and the corresponding fasta file with a set of consensus sequences for these (-eref parameter).

RetroSeq: A tool for discovery and genotyping of transposable elements from short read alignments

Version: 1.2
Author: Thomas Keane (thomas.keane@sanger.ac.uk)

Usage: /nfs/users/nfs_t/tk2/code/RetroSeqCheckouts/master/RetroSeq/bin/retroseq.pl -discover -bam <string> -eref <string> -output <string> [-srmode] [-q <int>] [-id <int>] [-len <int> -noclean]
    
    -bam        BAM file of paired reads mapped to reference genome
    -output     Output file to store candidate supporting reads (required for calling step)
    [-eref      Tab file with list of transposon types and the corresponding fasta file of reference sequences (e.g. SINE   /home/me/refs/SINE.fasta). Required when the -align option is used.]
    [-refTEs    Tab file with TE type and BED file of reference elements. These will be used to quickly assign discordant reads the TE types and avoid alignment. Using this will speed up discovery dramatically.]
    [-srmode   Search for split reads in the BAM file]
    [-minclip]  Minimum length of soft clippped portion of read to be considered for split-read analysis. Default is 30bp.
    [-noclean   Do not remove intermediate output files. Default is to cleanup.]
    [-q         Minimum mapping quality for a read mate that anchors the insertion call. Default is 30. Parameter is optional.]
    [-id        Minimum percent ID for a match of a read to the transposon references. Default is 90.]
    [-len       Minimum length of a hit to the transposon references. Default is 36bp.]
    [-rgs       Comma separated list of readgroups to operate on. Default is all.]
    [-exd       Fofn of BED files of regions where discordant mates falling into will be excluded e.g. simple repeats, centromeres, telomeres]
    [-align     Do the computational expensive exonerate PE discordant mate alignment step]

The discovery stage will produce an output file with lists of read pair names per TE type. Multiple discovery stage outputs can be inputted to the calling phase (i.e. to allow parallelisation of the discovery phase).

##Calling
The calling phase takes one or more outputs from the discovery phase as evidence and calls the Ref- TEV.
RetroSeq: A tool for discovery and genotyping of transposable elements from short read alignments
Version: 0.1
Author: Thomas Keane (thomas.keane@sanger.ac.uk)

Usage: retroseq.pl -call -bam \<string\> -input \<string\> -ref \<string\> -output \<string\> [-cleanup -reads \<int\> -depth \<int\>]
    
    -bam            BAM file of paired reads mapped to reference genome
    -input          Either a single output file from the discover stage OR a prefix of a set of files from discovery to be combined for calling
    -ref            Fasta of reference genome
    -output         Output file name (VCF)
    [-chr           call a particular chromosome only]
    [-depth         Max average depth of a region to be considered for calling. Default is 200.]
    [-reads         It is the minimum number of reads required to make a call. Default is 5. Parameter is optional.]
    [-q             Minimum mapping quality for a read mate that anchors the insertion call. Default is 30. Parameter is optional.]
    [-cleanup       Remove intermediate output files (yes/no). Default is yes.]

## Genotyping
In genotyping mode, the goal is to take a set of known TEVs and determine if they are also present in the sample sequenced.