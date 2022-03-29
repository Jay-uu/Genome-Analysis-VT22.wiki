## Goals
- Discover genes of metabolic interest in hypoxic and oxic zones by analysing expression levels
- Identify bacterial lineages in hypoxic and oxic zones

**Meta-goals**
- Learn how to analyse genomic data, structure a project, use GitHub/Uppmax/all the software.
- Practice skills in presenting a project and documenting the process.

## Methods and Software

| Task | Software | Running time |
| ----------- | -----------| ----------- |
| Trim Sequence reads | Trimmomatic | 30-140 min |
| Quality check reads| FastQC | 15 min |
| Metagenomic assembly (DNA) | Megahit | 6 h |
| Evaluate assemblies | QUAST or checkM | 45-2 h |
| Binning | Metabat | 30 min |
| Quality check of bins | checkM | 2 h |
| Annotate bins | Prokka and EggNOGmapper | 1 + 11 h |
| Map RNA to contigs | BWA/SAMtools | 4-6 h |
| Phylogenetic Placement | Phylophlan | 6 h |
| Cut out open reading frames | HTSeq | N/A |
| Read count | HTSeq | N/A |
 
*?? Denotes steps I'm not sure about whether to do or not

## Checkpoints
Time span: 29/3-17/5
# When to be done with each step:
- [ ] 30/3 Link Uppmax to github repository
- [ ] 19/4 Trimming, Read quality, Metagenomic Assembly
- [ ] 21/4 Assembly evaluation, Binning
- [ ] 27/4 Bin quality assesment + annotation
- [ ] 28/4 RNA mapping
- [ ] 11/5 Phylogenetic placement
- [ ] 13/5 Compulsory lab checkpoint - be done with analyses
- [ ] 13/5-17/5 Work on oral presentation and possibly conduct one or two extra analyses if time?
- [ ] 18/5 Final deadline for project - All documentation, code and conclusions/discussion needs to be uploaded to Github

## Time-sinks
The metagenomic assembly has a very long run time, and will take a full day. I should try to do this step as soon as possible.
The functional annotation, phylogenetic placement and RNA mapping also have long run times. In other words I should do them soon after the previous step has been done. The unknown factor of how long it will take me to figure out commands for the different software makes it difficult to plan ahead, but I will try to go to as many labs as possible so that I can receive help and not be stuck for too long on things. For example, if I have prepared a job for the metagenomic assembly I can make sure to run it from home before the next lab.

## Data Organization
Genome-Analysis-Project
 - Data
   - Raw Data
   - Meta data
   - Trimmed data
 - Code
 - Analyses
   - 01_preprocessing
   - 02_genome_assembly
   - 03_binning
   - 04_structural_annotation
   - 05_functional_annotation
   - 06_RNA_mapping
   - 07_phylogenetic_analysis
   - 08_ORFs
   - 09_read_count

## Checklist because it's fun to check boxes:
- [ ] Link Uppmax to github repository
- [ ] Download and organize metadata
- [ ] Trim sequence reads
- [ ] Quality check reads
- [ ] Metagenomic assembly
- [ ] Evaluate assembly
- [ ] Binning
- [ ] Quality
- [ ] Annotate bins
- [ ] Map RNA to contigs
- [ ] Phylogenetic placement
- [ ] Cut out open reading frames
- [ ] Find genes of interest (Read count)