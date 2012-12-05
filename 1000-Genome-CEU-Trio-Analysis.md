# Data Availability

The BAM files used in this analysis are available from:

ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/working/20120117_ceu_trio_b37_decoy/

# Reference Files

Reference genome: 
ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/

The Alu and L1 BED files are derived directly from [Repeatmasker](http://www.repeatmasker.org/species/homSap.html). A copy of the BED files used in the analysis are here:
ftp://ftp-mouse.sanger.ac.uk/other/tk2/RetroSeq/hg19/

Also, we used Alu and L1 sequence files to increase the sensitivity of the discover stage. These were derived directly from [Repbase](http://www.girinst.org/repbase/). A copy of the files used is here:
ftp://ftp-mouse.sanger.ac.uk/other/tk2/RetroSeq/hg19/hg19_probes.tgz

# Discovery Phase

The command lines used for the discovery stages were:

retroseq.pl -discover -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12878.clean.dedup.recal.bam -output CEUTrio.HiSeq.WGS.b37_decoy.NA12878.clean.dedup.recal.bam.candidates.tab -refTEs ref_types.tab -eref probes.tab -align

retroseq.pl -discover -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12891.clean.dedup.recal.bam -output CEUTrio.HiSeq.WGS.b37_decoy.NA12891.clean.dedup.recal.bam.candidates.tab -refTEs ref_types.tab -eref probes.tab -align

retroseq.pl -discover -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam -output CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam.candidates.tab -refTEs ref_types.tab -eref probes.tab -align

# Calling Phase
The command lines used for the calling phase were:

retroseq.pl -call -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12878.clean.dedup.recal.bam -input CEUTrio.HiSeq.WGS.b37_decoy.NA12878.clean.dedup.recal.bam.candidates.tab.nounknown -ref hs37d5.fa -output CEUTrio.HiSeq.WGS.b37_decoy.NA12878.clean.dedup.recal.bam.vcf -filter ref_types.tab -reads 10 -depth 400

retroseq.pl -call -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12891.clean.dedup.recal.bam -input CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam.candidates.tab.nounknown -ref hs37d5.fa -output CEUTrio.HiSeq.WGS.b37_decoy.NA12891.clean.dedup.recal.bam.vcf -filter ref_types.tab -reads 10 -depth 400

retroseq.pl -call -bam CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam -input CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam.candidates.tab.nounknown -ref hs37d5.fa -output CEUTrio.HiSeq.WGS.b37_decoy.NA12892.clean.dedup.recal.bam.vcf -filter ref_types.tab -reads 10 -depth 400