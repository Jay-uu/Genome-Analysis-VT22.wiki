# Goals
- Discover genes of metabolic interest in hypoxic and oxic zones by analysing expression levels
- Identify bacterial lineages in hypoxic and oxic zones

**Meta-goals**
- Learn how to analyse genomic data, structure a project, use GitHub/Uppmax/all the software.
- Practice skills in presenting a project and documenting the process.

# Methods and Software

| Task | Software | Running time |
| ----------- | -----------| ----------- |
| Trim Sequence reads | Trimmomatic | 30-140 min |
| Quality check reads| FastQC | 15 min |
| Metagenomic assembly (DNA) | Megahit | 6 h |
| Evaluate assemblies | metaQUAST or checkM | 45-2 h |
| Binning | Metabat | 30 min |
| Quality check of bins | checkM | 2 h |
| Annotate bins | Prokka and EggNOGmapper | 1 + 11 h |
| Map RNA to contigs | BWA/SAMtools | 4-6 h |
| Phylogenetic Placement | Phylophlan | 6 h |
| Cut out open reading frames | HTSeq | N/A |
| Read count | HTSeq | N/A |

# Checkpoints
Time span: 29/3-17/5
## When to be done with each step:
- [x] 30/3 Link Uppmax to github repository
- [x] 19/4 Trimming, Read quality, Metagenomic Assembly
- [ ] 21/4 Assembly evaluation, (New) Read-mapping, Binning
- [ ] 27/4 Bin quality assesment + annotation
- [ ] 28/4 RNA mapping
- [ ] 11/5 Phylogenetic placement
- [ ] 13/5 Compulsory lab checkpoint - Finish remaining analyses
- [ ] 13/5-17/5 Work on oral presentation and possibly conduct one or two extra analyses if time?
- [ ] 18/5 Final deadline for project - All documentation, code and conclusions/discussion needs to be uploaded to Github

## Time-sinks
The metagenomic assembly has a very long run time, and will take a full day. I should try to do this step as soon as possible.
The functional annotation, phylogenetic placement and RNA mapping also have long run times. In other words I should do them soon after the previous step has been done, probably using batch jobs.
The unknown factor of how long it will take me to figure out commands for the different software makes it difficult to plan ahead, but I will try to go to as many labs as possible so that I can receive help and not be stuck for too long on things.

# Data Organization
Genome-Analysis-VT22
 - data
   - raw_data
   - meta_data
   - trimmed_data
 - code
 - analyses
   - 01_preprocessing
   - 02_genome_assembly
   - 03_binning
   - 04_structural_annotation
   - 05_functional_annotation
   - 06_RNA_mapping
   - 07_phylogenetic_analysis
   - 08_ORFs
   - 09_read_count

## Script-naming scheme - TBD
### For data:
Samplesitetype_number_process_filetype

Samplesite is D1 or D3

Type is RNA or DNA

Number is 1 or 2 for the paired reads

Process: has it been trimmed or not

Example: D1DNA_1_trimmed_fastq
### For code:
number_step

Number = when it’s done in relation to the other scripts

Step = what it does

Example: 03_binning.sh
### For analyses:
step_software_output_data

This will probably vary the most depending on what is necessary. I might not need to specify the software if only one is used for a specific step.

Step: which analysis is being done

Software: with which software

Output: depends on the analysis, but is it a quality report or alignment for example

Data: if only run on a specific datafile – make clear which one for example D1DNA_1


# Checklist because it's fun to check boxes:
- [x] Link Uppmax to github repository
- [x] Download and organize metadata
- [x] Trim sequence reads
- [x] Quality check reads
- [x] Metagenomic assembly
- [ ] Evaluate assembly
- [ ] Binning
- [ ] Quality
- [ ] Annotate bins
- [ ] Map RNA to contigs
- [ ] Phylogenetic placement
- [ ] Cut out open reading frames
- [ ] Find genes of interest (Read count)