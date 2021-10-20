Welcome to the LSAH wiki!
# LSAH  (Long read sequence alignment in HLA)

<br>
Human leukocyte antigen (HLA) which also called as MHC (Major histocompatibility complex) are located on chromosome 6 and they have major role in immune system. HLA prediction is essential for organ transplantations. There are 2 main classes of HLA, HLA class I (HLA-A, HLA-B, HLA-C), and class II (HLA-DR, HLA-DP, HLA-DQ) haplotypes. HLA region is the most complex and polymorphic region in the human genome. Genetic heterogeneity is challenging task for typing the HLA alleles. Illumina Miseq, 454 and recently developed Pacbio long read sequencing are conventional supporting methods for HLA-typing. Although the accuracy of Illumina short read sequencing provide the stable result, there was a lack of prediction accuracy in long read sequencing of HLA typing method. In this reason, we have developed pipeline for long read sequence alignment in HLA. Our method implemented BLASTN and provide that extraction information for HLA from large BLASTN output files. Because of sequence heterogeneity problem, previous long read sequencing based HLA typing method is overestimated and the accuracy rate was quite low. Our method gives options for selection of HLA typing based on 2 digit based HLA type and frequency. This can be informative for researchers who are conducting HLA typing based studies using long read sequencing. 
<br>

<br>

## Pipeline 

**1. Making HLA-A, HLA-B, HLA-C, HLA-DR, HLA-DP, HLA-DQ Database using reference fasta file**

dustmasker -in HLA-A_gen.fasta -infmt fasta -parse_seqids -outfmt maskinfo_asn1_bin -out HLA-A_gene_dust.asnb

<br>

**2. Delete PCR primer sequences in sequencing fasta files**

insilico_PCR.pl: https://github.com/chmaraj/InSilicoPCR

perl in_silico_PCR.pl -s ./demultiplex.bc1001--bc1049.Q20.fasta -p Primersequence.txt -l 4970 -e > demultiplex.bc1001--bc1049.Q20.txt 2> 
multiple_demultiplex.bc1001--bc1049.Q20.fasta

<br>

**3. remove useless text in the output data**

sed '/Use of uninitialized value/d' multiple_demultiplex.bc1001--bc1049.Q20.fasta > processed_multiple_demultiplex.bc1001--bc1049.Q20.fasta
<br>

**4. running blastn program for alignment**

blastn -db HLA-A_gen_ref -query processed_multiple_demultiplex.bc1001--bc1049.Q20.fasta -out processed_multiple_demultiplex.bc1001--bc1049.Q20.fasta_HLA-result_A.out

<br>

**5. changing command for HLA 4 digit to 2 digit.**

<br>

**1) HLA 4 digit to 3 digit**

sed -i "s/\([0-9]*\)\:\([0-9]*\)\:\([0-9]*\)\:\([0-9]*\)/\1\:\2/g" processed_multiple_demultiplex.bc1001--bc1049.Q20.fasta_HLA-result_A_final.out

**2) HLA 3 digit to 2 digit**

sed -i "s/\([0-9]*\)\:\([0-9]*\)\:\([0-9]*\)/\1\:\2/g" processed_multiple_demultiplex.bc1001—bc1049.Q20.fasta_HLA-result_A_final.out

<br>

BLASTN alignment output file format 
>HLA:HLA04629 C*03:04:18 4287 bp
Length=4287
<br>
 Score = 2785 bits (1508),  Expect = 0.0
 Identities = 2547/3034 (84%), Gaps = 129/3034 (4%)
 Strand=Plus/Minus
<br>
Query  941   CAT-ACTTACTTGCAGCCTGAGTGTAGCTCCCTCCTTT-CTATCTGTGGGAAGAAAATGT  998
             ||| ||||||  |||||||||| | ||||||||||||| | | ||||||||||||||||
Sbjct  3058  CATCACTTACACGCAGCCTGAGAGCAGCTCCCTCCTTTTCCACCTGTGGGAAGAAAATGC  2999

<br>

<br>

**6. Running python script for extraction of Score, Identities and gap values from BLASTN alignment result files.**
<br>
Users can modify file input information to HLA-A, HLA-B, HLA-C, HLA-DR, HLA-DP, HLA-DQ 
  1) data_extraction_process1.py is data extraction code for Score and Identity information from BLASTN alignment output
<br>

  2) data_extraction_process2.py is data extraction code for Identity = 100%
<br>

  3) data_extraction_process3.py is data extraction code for Identity = 99%
<br>

**7. Running R script for calculating frequency and HLA typing**
<br>

example R command: 
<br>

> result<-read.csv("processed_output.csv")

<br>
> Freq(result$HLA)
<br>