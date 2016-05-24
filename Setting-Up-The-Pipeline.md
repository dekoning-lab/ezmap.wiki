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
<br />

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

### Running the pipeline


