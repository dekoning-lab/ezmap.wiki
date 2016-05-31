# Basic Setup

This page covers how to do a basic setup of the pipeline to get up and running. 

***

### Installation
1. Downlaod the current release of EzMap from github
2. Unzip the files
   ```
   unzip ezmap.zip
   ```

3. Optional: Move the EzMap folder somewhere else on the server/computer 
4. Run the included setup script to install all of the dependencies.<br />
   *Note: The script will install Numpy, Scipy, & Biopython, as well as download the required hg19 index for bowtie2 *<br />
   ```
   sudo sh setup.sh
   ```
5. Download the blast database that your going to be using with EzMap.

&nbsp;&nbsp;&nbsp;&nbsp;[FTP Link - NCBI Database of Viral Genomes](ftp://ftp.ncbi.nlm.nih.gov/refseq/release/viral/)

&nbsp;&nbsp;&nbsp;&nbsp;OR

&nbsp;&nbsp;&nbsp;&nbsp;http://www.ncbi.nlm.nih.gov/genome/viruses/
<br />


***
###Before Running the Pipeline
Make sure that all of the fastq files you want to process are in one folder.
```
Root
- Sample1.fastq
- Sample2.fastq
- Sample3.fastq
```
**OR** <br />
If using serial sampling mode (More than one set of samples) that each set is its own folder in.
```
Root/
- SampleSet1/
--- Sample1-1.fastq
--- Sample1-2.fastq
--- Sample1-3.fastq
- SampleSet2/
--- Sample2-1.fastq
--- Sample2-2.fastq
--- Sample2-3.fastq
```
***
### Running the pipeline
Once you have completed the setup use the following command to run the pipeline:

```
python3 pathTo/ezmap.py -d /path/to/fasta/files/ -projDir /path/to/output/folder/
```

If successful you will see something like this:
```
Starting EzMap 

Parsing config file...

/pathToSamples/Saliva
/pathToSamples/Saliva
/pathToResults/Saliva
Creating Sub directories in /pathToResults/Saliva
Setting up jobs for Step 1...
Starting step 1 jobs...
Setting up jobs for Step 2...
Starting step 2 jobs...
Setting up jobs for Step 3...
Starting step 3 jobs...
Setting up jobs for Step 4...
Queueing step 4...
Setting up jobs for Step 5...
Queueing step 5-1...
Queueing step 5-2...
Queueing step 5-3...
All required jobs have been created and queued for /pathToSamples/Saliva/...
EXITING...
```