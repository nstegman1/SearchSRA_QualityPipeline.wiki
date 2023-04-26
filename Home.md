# Overview #

Metagenomics is a recently-founded area of research that focuses on the sequencing of a community of microorganisms.
The metagenome is the total sum of DNA from this community of microorganisms. Metagenomics studies the structure and
function of this DNA from a group of organisms. Metagenomics is often used to study a specific community of microorganisms,
whether that be in the human body or somewhere else. There are two common approaches to sequencing metagenomic data.
The first one is amplicon sequencing, which amplifies a single piece of DNA, which would be the 16S gene in bacterial
communities. The second method of sequencing is whole shotgun (WGS) metagenomics, which is where random samples of the
microbial genome are taken without amplification and sequenced. This sequencing results in the mixture of all the DNA
in the microbial community sample. 

Understanding metagenomic sequencing is important because it builds the foundation of our project. Another important 
aspect of our project is NCBI’s Sequence Read Archive (SRA), which is the biggest publicly available repository of 
high throughput sequencing and includes metagenomic sequencing of microbial communities. This storage of raw sequencing 
data and alignment information allows for increased reproducibility of previously done research as well as discovering
new phenomena in our world through data analysis. This database is a part of the International Nucleotide Database
Collection (INSDC), which is in collaboration with NCBI, the European Bioinformatics Institute (EBI), and the DNA Data
Bank of Japan (BBBJ). Submitting files in the .bam format is preferred, which can store aligned or unaligned reads.
From there, a user can convert the files to other formats by using the NCBI SRA Toolkit.

SearchSRA is a bioinformatics tool that is used to mine for metagenomic sequences for specific genes or genomes of
interest. It is roughly similar to BLAST as it searches for a specific sequence within the SRA database. But, this 
tool is important because BLAST does not work on the SRA database. The results that can come from SearchSRA can help
determine what genomes or metabolisms are found in a particular environment. It can also figure out if a given environment
has a specific gene, protein, genome, or metabolism, or if a particular gene is conserved across environments. The 
computations to lead to these conclusions require large computing and storage capabilities, which SearchSRA provides.
This is a heavily used tool with about 3,000 runs per month of WGS data and about 100TB of data. To summarize, SearchSRA
is a tool used to search for a particular gene or genome within metagenomic data stored within the SRA database. Dr. Putonti
would like to focus on mining for virus genomes in metagenomes within the SRA database. 

# Context #

SearchSRA is a useful tool in metagenomic analysis that allows researchers to compare sequences to existing metagenomic data stored in the SRA database. Users input their data in .fasta format, which is then mapped to existing records in the SRA database. The program then outputs “hits” that the input data mapped to, including the SRA accession of each hit and quality scores related to the number of sequences from the input data that map to each individual hit. This information is helpful to narrow down the range of data from SRA that researchers should examine for their specific project. 

However, the issue at hand is that the SearchSRA program does not reveal any information about how the input sequences are mapping to the sequences from SRA, including whether a sequence maps to just one section of a hit or if it maps to the entire gene/genome of interest from the hit. A good quality hit would ideally map to the entire sequence and not just a portion of it, indicating that this hit is actually in the metagenome. At the moment, the process of determining the quality of these hits and whether they are actually in the metagenome being studied is being done by hand. This process includes retrieving the SRRs of each hit from SRA and then using software to map each SRR onto the sequence of interest. This outputs either a bam or sam file which is used to see if there are reads that cover the whole gene/genome of interest. This project is necessary so that the process described can be automated and performed easily multiple times with different data. Dr. Putonti would use the pipeline primarily to mine for viruses, finding out whether a virus in a specific metagenome exists in other metagenomes.

# Goals and non-Goals #

* Build a pipeline that measures the quality of hits provided by SeachSRA
* Use Biopython to filter hits that return alignments to the whole genome/gene instead of multiple hits to one place
* Create easy-to-follow instructions for everyone 
* We are not making a publicly available resource identical to BLAST

# Proposed Solution #

Our goal is to create a bioinformatic pipeline that filters through matches between the input .fasta file and metagenomes from SRA provided by the SearchSRA tool. One of the files that the pipeline will output is a .csv file that sorts the hits in descending order based on the number of times the input matches to a specific location in the metagenome. 

### Useful Links:

We have provided some useful resources that are essential to this project.

SearchSRA tool:

https://www.searchsra.org/

SRA Database:

https://www.ncbi.nlm.nih.gov/sra

SRA ToolKit GitHub:

https://github.com/ncbi/sra-tools


### Pipeline Breakdown:
In order to run our pipeline, a genome fasta formatted file must be entered into SearchSRA, which searches through the SRA database for similar sequences to the input genome. SearchSRA takes about three hours to run, and then outputs a folder containing 25 different folders, each filled with .bam and .bai files, some of which contain no information. This folder of all the result files and the original genome fasta file, as well as an optional coverage threshold, can then be inputted into our pipeline by executing our Python script from the Unix terminal. The input is then parsed with argparse and a folder to conduct the analysis is made with os. The nonempty .bam files are parsed with glob and converted to .pileup files using samtools mpileup and then each .pileup file is parsed in order to determine the level of coverage that it has to the query fasta file, obtained from the number of lines in the pileup file which represent unique locations mapped. We defined coverage as the number of individual locations that match between the input sequence and the SRA hit, divided by the length of the input sequence for standardization. This was the main metric used to determine if there were multiple hits to multiple places in the query fasta file. The other metric we reported was the average read count of the hit, which was obtained from the lines of the pileup files and then averaged for each hit. The SRA accession of each of the filtered hits is used to retrieve the SRA record in XML format from NCBI using Biopython’s Entrez.efetch. ElementTree is then used to parse each XML file for the study names associated with them, termed the metadata. Each SRA hit above the coverage threshold is then outputted to the log file, including its SRA accession number, the query coverage percentage, the average read count, and the metadata.


![Design Document Flowchart (7)](https://user-images.githubusercontent.com/125703056/234431225-1683eeda-a7f7-4c92-a53b-ceddc006f978.jpg)



# Milestones

This section outlines the tasks that we will perform each week. We have both outlined the general roles that each person will take on as well as what specifically each person will do in a given week. The table outlines the week, what is due, and what each group member needs to accomplish each week. 

This is simply an estimation of what will be accomplished each week, so changes to these milestones will most likely occur. These milestones reflect a project that was done successfully and equally by each group member based on their strengths. 
Although everyone will be involved with any aspects of this project, here are the main areas of the project that each group member will be contributing to:

Yari: Writing and presentations, formatting output .csv file, application note, testing code

Mads: Testing code, documentation of code writing, finding test code

Natalie: Bulk of coding pipeline, updating repository, testing code





Here is the table of what group members will be roughly doing each week:


Week | Happenings | Yari | Mads | Natalie
-- | -- | -- | -- | --
March 20-24 | Design Document, Initial Presentation | Goals and non-goals, meet Dr. P, plan weekly milestones | Description of problem, meet with Dr. P | Background Information, meet with Dr. P, organize design document, update github repo,
March 27-31 | Repo Check #1, 5-min Progress Presentation | Update Repo, make progress presentation #1 | Comment Natalie's code, help with progress PPT #1, research bam and pileup files, update repo | Get test data to start coding pipeline, Start with Running SRASearch and fastq-dump
April 3-7 | Easter Break | Progress Presentation, start application note | Ran SearchSRA, keep github up to date | Get coverage data, test with different phage genomes
April 10-14 | Repo Check #2, 5-min Progress Presentation | Test Natalie's code, update application note, progress PPT #2, update repo | Test Natalie's code, help with progress PPT #2, update repo | Meet with Dr. P
April 17-21 | Repo Check #3, rough draft app note | Test Natalie's code, Rough draft app note, update repo | Test Natalie's code, fetching metadata from each SRA record | Use a real data from Dr. P, update flowchart and application note
April 24-28 | Final Presentation | Continue work on application, final presentation | Continue work on testing code and updating code documentation | Integrate feedback from hacking activity, edit final presentation
May 1-5 | Final Project Code, Final App Code | Finalize final app | Test final project code | Finalize code and documentation



</b>









