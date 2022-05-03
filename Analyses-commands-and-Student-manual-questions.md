# Manual Questions
## FastQC
- What is the structure of a FASTQ file?
FASTQ files store information about a sequence and the sequence in text. <br />
@Sequence identifier line <br />
Sequence line <br />
+Quality score identifier line <br />
Quality score line <br />
Example: <br />
@SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101 <br />
TCTGTTTTGAGTTTTTTATTCCTCGATGCCGTGTAGTTTCGCTTTTTACCACCCTTGTACTCACATGTGCATTCCGAGCATTCCAAGTGAATTGTCTCTCT <br />
+SRR4342129.1/1 MADRID:252:C5PKHACXX:6:1101:2163:2230 length=101 <br />
BCCFDFFFHHHHHJJJJJJJIJJJJJJJJJJDHHIIJJJJJJJJJJJJJICGIIIJIHGHHHHHFFFFFFEEEEEEDDDDDDDEEDDCDDEFEDDEDDDDD <br />

- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

## Trimmomatic
- How many reads have been discarded after trimming?
For D1RNA there was 1304686 read pairs and 288805 (22.14%) were dropped.
For D3RNA there was 1213040 read pairs and 369290 (30.44%) were dropped.
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
Leading removes bases with a quality lower than specified at the beginning of reads and trailing does the same thing except at the end of reads. Slidingwindow evaluates and trims reads by looking at several bases and evaluating the average quality. It cuts where the average quality is less than specified. The size of the window can be selected.

## Megahit
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
  For the D1DNA assembly I got 89614 contigs, and for D3DNA 88130 contigs, according to metaQuast. 
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?

## Quast
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
My D1 assembly had 55.854% of bases map back to the reference genome Synechococcus_sp._RCC307.
My D3 assembly had less than 0.1% of bases map back to a multitude of reference genomes.
Since the samples are from sites that haven't been studied much the low similarities aren't very surprising. I am actually surprised that so much of the contigs from the D1 site mapped back to a single genome. But, the D1 site is the "control" where there is a higher level of oxygen, meaning that other organisms are able to thrive and probably these have been studied more, So maybe it isn't so strange actually.
- Why do you think your assembly is better/worse than the public one?
I'm not sure it is really comparable, because they're so different. If I wanted to construct a full genome for a single organism of course my assemblies are worse, but since it's metagenomic data it's better for my purpose of studying novel genomes!
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes. Is this expected?
Yes.
- Does that mean your assembly is bad? Why?
No. Since it is metagenomic data, there's probably a lot of organisms that haven't been sequenced before/don't have any reference genomes.

## Samtools
- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the
fastq quality?
- How are these variantes distributed along the genome?

## CheckM
- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
- What is the difference between the estimates of “contamination” and
“heterogeneity”?
- How precise are the taxonomic ID’s you initially got?
- Is it useful to have a rough ID of your assembled genome? Why?

## PROKKA
- What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?

# Commands
## FastQC v0.11.9 on raw RNA data

```
fastqc SRR4342137.1.fastq.gz  SRR4342137.2.fastq.gz  SRR4342139.1.fastq.gz  SRR4342139.2.fastq.gz -o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_raw/
```

## FastQC v0.11.9 on trimmed DNA
The DNA reads were provided by the TA's and already trimmed.
``` 
fastqc SRR4342129_1.paired.trimmed.fastq.gz  SRR4342129_2.paired.trimmed.fastq.gz  SRR4342133_1.paired.trimmed.fastq.gz  SRR4342133_2.paired.trimmed.fastq.gz -o o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_trim
```
## Trimmomatic on raw RNA
Getting rid of adapters, short reads, remove low quality bases from starts and ends of reads.
```
java -jar /sw/bioinfo/trimmomatic/0.39/snowy/trimmomatic-0.39.jar PE -threads 16 -trimlog D1RNA_trim.log /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342137.1.fastq.gz /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342137.2.fastq.gz -baseout D1RNA_trimmed.fq.gz ILLUMINACLIP:illumina_adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:50
```
```
java -jar /sw/bioinfo/trimmomatic/0.39/snowy/trimmomatic-0.39.jar PE -threads 16 -trimlog D3RNA_trim.log /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342139.1.fastq.gz /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342139.2.fastq.gz -baseout D3RNA_trimmed.fq.gz ILLUMINACLIP:illumina_adapters.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:50
```

## FastQC v0.11.9 on trimmed RNA
```
fastqc D1RNA_trimmed_1P.fq.gz  D1RNA_trimmed_1U.fq.gz  D1RNA_trimmed_2P.fq.gz  D1RNA_trimmed_2U.fq.gz -o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_trim
```
```
fastqc D3RNA_trimmed_1P.fq.gz  D3RNA_trimmed_1U.fq.gz  D3RNA_trimmed_2P.fq.gz  D3RNA_trimmed_2U.fq.gz -o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_trim
```

## Megahit v1.2.9 for metagenomic assembly
I unzipped the files for D3DNA, but it isn't neccessary to run megahit so I didn't do that for D1DNA.
```
megahit --kmin-1pass --k-min 65  --k-max 105 --k-step 10 -1 D1DNA_trimmed_1.fastq.gz -2 D1DNA_trimmed_2.fastq.gz -o $HOME/genome_analysis_project/Genome-Analysis-VT22/data/assembly/D1DNA_assembly/megahit_04-18
```
```
megahit --kmin-1pass --k-min 65  --k-max 105 --k-step 10 -1 D3DNA_trimmed_1.fastq -2 D3DNA_trimmed_2.fastq -o $HOME/genome_analysis_project/Genome-Analysis-VT22/data/assembly/D3DNA_assembly/megahit_04-18
```
## QUAST v5.0.2 (MetaQUAST mode) with python3.7 for assembly evaluation
```
#To aquire reference genomes
metaquast.py $HOME/genome_analysis_project/Genome-Analysis-VT22/data/assembly/D1DNA_assembly/megahit_04-18/final.contigs.fa -o $HOME/genome_analysis_project/Genome-Analysis-VT22/analyses/02_genome_assembly/quast_eval_D1DNA
```
## BWA for DNA mapping
```
#constructing index
bwa index $HOME/genome_analysis_project/Genome-Analysis-VT22/data/assembly/D1DNA_assembly/megahit_04-18/final.contigs.fa
#Mapping
bwa mem -t 2 $DATA/assembly/D1DNA_assembly/megahit_04-18/final.contigs.fa $DATA/trimmed_data/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz  $DATA/trimmed_data/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz | samtools view -@ 2 -b - > $DATA/assembly/D1DNA_assembly/read_map/D1DNA_map.bam
#Sorting by reference coordinates (done in interactive session in the folder with the bam file)
samtools sort D1DNA_map.bam -o D1DNA_map_sorted.bam
```
## MetaBat v2.12.1 for binning assembly
```
runMetaBat.sh <path_to_file-directory>/final.contigs.fa <path_to_file-directory>/D1DNA_map_sorted.bam
```
## CheckM v1.1.3 for evaluating bins
```
checkm lineage_wf -t 2 -x fa --reduced_tree $GAVT22/analyses/03_binning/D1DNA_bins/final.contigs.fa.metabat-bins/ $GAVT22/analyses/03_binning/D1DNA_bins/bins_eval
# Show a plot with completeness and contamination stats
checkm qa lineage.ms . 
```
## PROKKA v1.14.6 for annotating bins
### with BioPerl v1.007001
```
#for bacteria
prokka –outdir $GAVT22/analyses/04_annotation/<a_new_directory> –prefix bin_${i}_genome $D3BINS/bin.${i}.fa
```
```
#for archea
prokka --kingdom Archaea –outdir $GAVT22/analyses/04_annotation/<a_new_directory> –prefix bin_${c}_genome_arch $D3BINS/bin.${c}.fa
```
## BWA and samtools for RNA mapping to bins
```
cd $D1BINS
for infile in *.fa
do
 bwa index $infile
 bwa mem -t 2 $infile $RNA/D1RNA_trimmed_1P.fq.gz $RNA/D1RNA_trimmed_2P.fq.gz | samtools view -@ 2 -b - > $SNIC_TMP/${infile}_RNA_map.bam
 samtools sort $SNIC_TMP/${infile}_RNA_map.bam -o $OUT/D1_maps/${infile}_RNA_map_sorted.bam
done
```