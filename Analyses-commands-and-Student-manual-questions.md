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
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?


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
checkm lineage_wf -t 2 -x fa $GAVT22/analyses/03_binning/D1DNA_bins/final.contigs.fa.metabat-bins/ $GAVT22/analyses/03_binning/D1DNA_bins/bins_eval
```