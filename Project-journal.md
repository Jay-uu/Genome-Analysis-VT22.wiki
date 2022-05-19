### 2022-03-28
Created a github account and made a repository for my project. 
Started making a wiki page for my project plan and created this journal.

### 2022-03-29
Finished my project plan. Created an ssh key between Uppmax and github.
Created directories and practiced using the Github repository.

### 2022-03-30
Got sick and couldn't attend the lab.
Downloaded the metadata for my samples, added a page with the raw data and which sites the samples are from on github based on feedback from the TA.

### 2022-03-31
Added a preliminary naming convention for my files in the project plan.

### 2022-04-02
Added symbolic links to the raw and trimmed data provided from the TAs, also checked that the links work.
Set up a .gitignore file.
Uploaded the metadata to Uppmax.

### 2022-04-06
Uppmax was down for maintenance today, so I couldn't do any work there. Instead I read the manual for Trimmomatic and started figuring out which commands and parameters to use.

### 2022-04-08
Ran fastqc on the raw RNA-reads, trimmed the RNA reads, ran fastqc on trimmed DNA and RNA. Started working on an analysis page and how to format it well.

### 2022-04-11
I had some issues with pushing to github using ssh, it kept asking for password instead. After lots of trial and error, I basically had to remove the old https connection and follow a tutorial for how to make an ssh connection. It wasnt enough to just have the key. If I remember I can tell the TAs that it would be good to change these instructions in the student manual for next year since password-connection isn't supported anymore.

### 2022-04-12
I was checking my FASTQC output and saw that a lot of adapters had not been removed from my RNA reads. I realised that I had used to wrong adapter file for the trimming (it is not provided with trimmomatic). I found the adapters [here](https://github.com/vsbuffalo/scythe) because it was linked in the paper. Since there is no lab today I don't have priority for jobs, but I wrote and submitted a batch job for redoing the trimming with the correct adapter file.

### 2022-04-13
I evaluated yesterdays trimming of the RNA using fastqc, this time with batch scripts because there's no lab scheduled. None of the outputs had any adapters identified in the "overrepresented sequences" table this time, but some of the data was hard to understand. For example, the "per tile sequence quality" is not part of the tutorial nor manual so I'm not sure how to interpret it. In general it seems like the paired forward reads had the best quality and the reverse unpaired reads the worst, but I think I'll need some help interpreting it and to decide if I should try to do any more trimming. 19/4 the TA will go through how to interpret the fastqc output with everyone. I'm thinking that I'll read the manual for megahit and start writing a script, but not run it until I know if I have to do more trimming.

### 2022-04-18
I realised that I don't have to assemble from the RNA data that I trimmed, only from the DNA data that was provided by the TAs. I tried assembling with my own settings for kmer lengths etc. and that finished in a few hours. Megahit also had a preset for metagenomic data so I tried running that as well, but it got cancelled because it took too long. I think this means I should use my own settings. I choose k-mer length based on what they had used in the original study, which is pretty long k-mers. I think this makes sense because I'm not looking for individual variation, but general patterns. Metagenomic data is already so complex so it's worth losing some variation for data that is more robust.

### 2022-04-19
I went through my RNA FASTQC graphs with Emil, who said that despite some of the plots being weird the overall data is good. Basically, the tile graph had some bad reads but the per base quality was really good.
I also wrote scripts for running metaquast on my assemblies and submitted them to slurm.
I started reading up on metabat as well.
An interesting problem was that the instructions for QUAST said to write "python metaquast.py etc etc" but because I'm using uppmax the available metaquast script had been edited and if I specified python before it didn't work. In other words I can just run it with "metaquast.py" after loading the quast module.

### 2022-04-21
I had some files clogging up my storage that I had to remove. After that I rerun the metaquast analysis (because it had been interrupted), indexed my assemblies, started mapping my DNA reads to my assemblies and started writing on the binning script. All of this took a lot of time and I'm a little behind schedule.

### 2022-04-27
To prepare a little for the lab in the afternoon I started the morning with trying out my binning script. I discovered some issues that I think I managed to fix, but also I need to sort the bam files I got from the mapping. That will be my first task at the lab today.
Today I sorted the bam files (from mapping DNA reads to assembly), I also had to solve a storage space issue, I binned both assemblies which created 16 (D1) and 31 (D3) bins. I also read up on how to use checkM, wrote scripts and submitted them to slurm. Then I spent some time trying to answer a few of the manual questions and looking at some earlier results.

### 2022-04-28
I had to redo the checkM scripts, because something was wrong. I got it to work and looked at the simple summary of the bins. After that I started writing scripts for doing functional annotation and tested it out. 

### 2022-04-29
I was almost out of space on uppmax again. It is my assemblies that take up the most space, despite being in .bam format. I tried compressing them but it didn't seem to do much. I decided to store my assemblies locally for now.

### 2022-05-03
I wrote a script for running bwa and samtools on my bins to map my RNA reads to each bin, then ran it.
Started reading up on phylophlan. Special instructions were posted by Emil on slack.
After some struggles, I think I managed to get the phylophlan script running. It will take some time so I wont have time to evaluate the results until next time. Next time: figure out how to analyse the output from phylophlan!

### 2022-05-11
I looked at the tree-files from phylophlan using [icytree](https://icytree.org/) and it looked pretty nice! I'm not sure what the differences between the nwk file and xml file are, so I will have to ask that on the next lab.
I also started writing a script for running HTseq to do a read count, but apparently the gff files from prokka has the genome sequence at the end of the file which doesn't work with HTseq. I could just edit the files manually, but I'll see if I can figure out a smarter way to do it first.
I also encountered an error with pushing to github, because I had accidentally commited some files that are too big which meant that the push never finished (and a warning from uppmax support, oops). After some searching on how to get rid of commits I found a really nice guide [here](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/How-a-git-reset-and-push-to-remote-works-on-previous-local-commits) and managed to fix the issue.
New problem! Either I deleted both my annotation and RNA mapping folders while testing other ways to fix the git push issue, or that's what the guide I linked earlier does. Since I have my scripts saved I just have to submit them to slurm again, but it is still a bummer. I'll need to ask if this means I'll also need to redo the later analyses.

### 2022-05-12
So I made a catastrophic mistake today and accidentally deleted all my D3 bins. It wasnt until after I made new ones that I saw that I had them saved on github. In other words today I have: Uploaded my D3 assembly do uppmax, ran metabat, ran checkm. ran prokka, ran phylophlan again, visualised the tree in icytree. I also started changing the wiki so that each analysis had its own page and will need to clean up my notes I've taken to be on the wiki for each analysis.

### 2022-05-13
Today I have run HT-seq to count the RNA reads to the bins. I also realised that I need to re-run phylophlan because of some mistakes so I can properly evaluate the results.
I've extensively worked on the wiki as well.

### 2022-05-14
I downloaded figtree and visualied my tree. I couldn't tell much from it because too much was going on so I decied to look at the text-files with confidence levels instead. I want to note that in my script I had allowed for phylophlan to run up to 6 hours, and the run finished after 05:59:53 (meaning it could have been cancelled and my results lost if it took just 7 seconds more). Phew!
I spent a lot of time working on the wiki.

### 2022-05-15
I worked on the wikit. I also downloaded the HTseq results and sorted the files according to the highest read counts. I feel like there should be a way to automate the provess of sorting the files as well as connecting the gene ID with the annotation but I'm not sure how to do that. I'm also not sure how to present the results of this step and will have to ask tomorrow.

### 2022-05-16
My brain is goo. I've been working on the wiki. I've also started working on a script for matching the read counts with the products of the genes to get more of an idea of what genes are highly expressed. I started working on plotting the read counts in R. I wanted to do it in python but ran into some errors were my preferred environment didn't have the packages I wanted and it's apparently very difficult to get them. But maybe I should look at another environment instead?

### 2022-05-17
I've been working on the wiki, manual questions. Finished the plots in R. Had to rerun the metaquast eval for D1 because I noticed a mistake in my script. Had to figure out a way to count the number of times say, "hypotehtical protein" appears in all bin annotations so I could summarise it. Worked on a way to count how many reads were not mapped. I just want to note, that maybe it doesn't look like these things take so much time, but I worked on this for two full days during the weekend and both yesterday and today I have been working morning to night. If some future student finds this: please don't follow my example - set reasonable expectations!

### 2022-05-18
I don't know how this happened but my .fa files for my D3 bins are just gone. This means for example that I can't map the RNa reads from the D1 site to my D3 bins, which would have been a fun possible extra analysis. Instead I am trying to run [Kraken](http://ccb.jhu.edu/software/kraken/MANUAL.html) on my DNA reads directly to identify what taxonomies are present in my samples. I'm excited to see if it works, because it would be pretty cool to know different ways of extracting similar information. I did also try to run metaphlan, but it didn't work because I didn't have permission to certain files. Given time and help (shoutout to Emil for being a great TA) I could probably solve it, but considering that the deadline is tomorrow I don't think that's possible.
I've been working all day on answering the last student manual questions, making my wiki look good, clearing up some of my own questions and working on the presentation.

### 2022-05-19
I finished the project!! I feel like I could continue working on it forever, just for fun, now that the stress has diminshed a bit. Today I finished structuring the wiki and pushed remaining scripts, added the pages for the extra analyses. I also managed to run Kraken2 including visualising the data and writing up my results on the wiki. My presentation is basically done, except that it's probably too long. But possibly I can practice a bit and maybe skip some slides if neccessary.