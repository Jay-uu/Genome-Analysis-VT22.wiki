# FastQC on raw RNA data

```
fastqc SRR4342137.1.fastq.gz  SRR4342137.2.fastq.gz  SRR4342139.1.fastq.gz  SRR4342139.2.fastq.gz -o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_raw/
```

# FastQC on trimmed DNA
The DNA reads were provided by the TA's already trimmed.
``` 
fastqc SRR4342129_1.paired.trimmed.fastq.gz  SRR4342129_2.paired.trimmed.fastq.gz  SRR4342133_1.paired.trimmed.fastq.gz  SRR4342133_2.paired.trimmed.fastq.gz -o o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_trim
```
# Trimmomatic
Getting rid of adapters, short reads, remove low quality bases from starts and ends of reads.
```
java -jar /sw/bioinfo/trimmomatic/0.39/snowy/trimmomatic-0.39.jar PE -threads 16 -trimlog D1RNA_trim.log /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342137.1.fastq.gz /proj/genomeanalysis2022/Genome_Analysis/3_Thrash_2017/RNA_untrimmed/SRR4342137.2.fastq.gz -baseout D1RNA_trimmed.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:50
```
# FastQC on trimmed RNA
```
fastqc D1RNA_trimmed_1P.fq.gz  D1RNA_trimmed_1U.fq.gz  D1RNA_trimmed_2P.fq.gz  D1RNA_trimmed_2U.fq.gz -o ~/genome_analysis_project/Genome-Analysis-VT22/analyses/01_preprocessing/fastqc_trim
```