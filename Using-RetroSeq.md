RetroSeq is a tool for discovery and genotyping of transposable element variants (TEVs) (also known as mobile element insertions) from next-gen sequencing reads aligned to a reference genome in [BAM](http://samtools.sourceforge.net) format. The goal is to call TEVs that are not present in the reference genome but present in the sample that has been sequenced (Ref-). 

If you want to find if a transposable element that is present in the reference genome is not found in your sample (a deletion in structural variation terminology), then you should use a structural variation deletion caller such as [Breakdancer](http://www.nature.com/nmeth/journal/v6/n9/abs/nmeth.1363.html).

RetroSeq is a two phase process, the first being the read pair discovery phase where discorandant mate pairs are detected and assigned to a TE class (Alu, SINE, LINE, etc.) by using either the annotated TE elements in the reference and/or aligned with Exonerate (Slater and Birney, 2005) to the supplied library of viral sequences.

## Discovery
In discovery mode, the goal is to find novel TEVs that are not already known. Discovery is a two stage process - initially you find candidate read pairs to support a potential call and then the second stage (or calling), you examine candidate regions for a TEV. You can get the usage for discovery mode by running the binary with the -discover option to produce the following usage:

RetroSeq: A tool for discovery and genotyping of transposable elements from short read alignments
Version: 0.1
Author: Thomas Keane (thomas.keane@sanger.ac.uk)

Usage: retroseq.pl -discover -bam \<string\> -eref \<string\> -output \<string\> [-q \<int\>] [-id \<int\>] [-len \<int\> -clean \<yes/no\>]
    
    -bam        BAM file of paired reads mapped to reference genome
    -eref       Tab delimited file with each line consisting of transposon name/ID and the corresponding fasta file of reference sequences (e.g. SINE   /home/me/refs/SINE.fasta)
    -output     Output file to store candidate supporting reads (required for calling step)
    [-noclean   Do not remove intermediate output files. Default is to cleanup.]
    [-q         Minimum mapping quality for a read mate that anchors the insertion call. Default is 30. Parameter is optional.]
    [-id        Minmum percent ID for a match of a read to the transposon references. Default is 90.]
    [-len       Miniumum length of a hit to the transposon references. Default is 36bp.]
    [-rgs       Comma separated list of readgroups to operate on. Default is all.]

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