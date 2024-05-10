# Read preprocessing

## 00_FastQC
---
| [FastQC Documentation](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | Version| 0.11.9 | 
|:---:|:---:|:---:|

### Introduction
When genome data has been extracted and put through a lab for sequencing, the resulting nucleotide basepair reads are available for processing. As part of the preprocessing pipeline, upon receiving this data, we first need to check the quality of the reads in order to infer what preprocessing methods are appropriate to perform. A popular software used for quality control on freshly sequenced (trimmed/untrimmed) data is `FastQC`. By using FastQC, we may input `.bam`, `.sam`, or fastq formats (`.fastq`, `.fq`) in order to retrieve the relevant quality scores for the read.  Moreover, it is able to provide insight into the particular adapters used when working with Illumina reads, which is useful for library selection for the subsequent trimming of these adapters, which itself is commonly the next step in the pipeline process.



## 01_Trimmomatic
---
| [Trimmomatic Documentation](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) | Version| 0.39 | 
|:---:|:---:|:---:|

`Trimmomatic` is a tool used for preprocessing the resulting reads from Illumina Next-Generation Sequencing (NGS) data. The following script was ran to perform trimming on the genomics data of the Illumina reads.

```
java -jar $TRIMMOMATIC_ROOT/trimmomatic.jar \
PE -threads 2 -phred64 \
-trimlog ./logs/trimmomatic_logs.txt \
-basein $illumina_base \
-baseout $base_dir/trimmed_data/Illumina_1_trimmed.fq.gz \
ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10 \  # no illumina adapters in sequence found, so this doesn't do anything
SLIDINGWINDOW:5:20:10 \
```

The table below showcases the common paremeter fields and their respective descriptions used in running this software.
- `-phred64`: Convert quality scores to Phred-64
- `PE`: Specifies that our reads are paired-end reads
- `-basein` and `-baseout` specify the locations at which the files will be read from and to, with the software automatically identifying the trend in filenaming and adjusting its outputs accordingly. (i.e., it will identify `*_1_*` in the filename as the read and programmatically process files with a similar name handle, but where this identifier is incremented to `*_2_*`, `*_3_*`, etc...)
- `ILLUMINACLIP`: Cut adapter and other illumina-specific sequences from the read.
    - the `TruSeq3` adapter was used with the paired-end configuration using a `2:3:10` parameter. These values represent the seed mismatches allowed, palindrome clip threshold, and simple clip threshold, respectively.
- `SLIDINGWINDOW`: Performs a sliding window trimming approach. It starts
scanning at the 5‟ end and clips the read once the average quality within the window
falls below a threshold.

In addition to providing a trimmed output, the use of `trimmomatic` helps inform us of the total loss of reads or the survival rate post-trim.


## 02_FastQC (on Trimmed Data)
---
Following the same logic as previously mentioned, we can use `FastQC` for a comparative view on the descriptive differences between pre-trimmed and the now-trimmed data quality. By removing low-quality bases and regions, the overall quality of the read improves, which can lead to better downstream analysis results. Per the images below, trimming resulted in a noticeable improvement on the quality of our Illumina reads.

Pre: <Img>
Post: <Img>

## 03_MultiQC
---
|[MultiQC documentation](https://multiqc.info/docs/) | Version| 1.12 | 
|:---:|:---:|:---:|


MultiQC is a tool used to aggregate all quality reports into a single interface for a centralized overview, including access to all of the relevant report of the QC software(s) used (i.e., `FastQC` in our case). The figure below depicts the interface, and while this interface offers us an alternative insight and provides an easy point for comparative analysis of the QC of the different reads, it does not in itself add additional functionality beyond this.

<img: multiqc interface>


# Assembly
Following an initial assessment of the NGS data quality scores pre- and post- trim and preprocessing of the read data, it is time to assemble the fragmented reads into a single assembly representing the sampled genome. Several software packages are available to meet this purpose, and assemblers may have varying performance based on the complexity and nature of the input data (e.g., the complexity of the genome being analyzed). For the purpose of this project, two *de novo* assemblers were elected for the job: `Flye` and `SPAdes`.


## 04_Flye
---

| [Flye documentation](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md) | Version | 2.9.1 | 
|:---:|:---:|:---:|


`Flye` is one of two assemblers used for the *de novo* assembly of the genome. It reads in PacBio or Nanopore reads (or, alternatively, a combination/hybrid of both). The input arguments for running the software is relatively straightforward, as only an input directory and output directory is provided. Additionally, the type of read is assigned by using the `--pacbio-raw` flag for PacBio reads, the `--nano-raw` for Nanopore reads, or both for the hybrid read. Moreover, it was possible to run the program multithreaded by specifying the total threadcount (`$t`=2 in our case).

**PacBio**
```
flye --threads $t --pacbio-raw $in/PacBio/* --out-dir $out/pb
```

**Nanopore**
```
flye --threads $t --nano-raw $in/Nanopore/* --out-dir $out/np
```

**Combined "hybrid"/psuedo-hybrid assembly**
```
flye --threads $t --pacbio-raw $in/PacBio/* --nano-raw $in/Nanopore/* --out-dir $out 
```


### 05_SPAdes
---
| [SPAdes documentation](https://github.com/ablab/spades) | Version | 3.15.5 | 
|:---:|:---:|:---:|

`SPAdes` is the second of the assemblers used, and a popular alternative to `Flye` for use with Illumina + PacBio reads and specifically designed for use on bacterial single-cell or multi-cell datsets.

The following command was used for the `SPAdes` assembler:
```
spades.py -1 $il_read1 -2 $il_read2 --pacbio "$out/PacBio_reads_compressed.fastq.gz" -o $out/spades && rm "$out/PacBio_reads_compressed.fastq.gz"
```
Where:
- `-1` signifies the first Illumina read
- `-2` signifies the second Illumina read
- `--pacbio` is the flag to indicate the following input is a zip of the PacBio reads
- `-o` is the output directory
- `rm` is a follow up command that removes the zipped PacBio file, as we will not need it for further downstream analysis and still retain access to the original PacBio reads used previously.

<What does it output>


### 06_QUAST (Quality Assessment Tool for Genome Assemblies)
---
| [QUAST documentation](https://sourceforge.net/projects/quast/) | Version | 5.0.2 | 
|:---:|:---:|:---:|




### 07_MUMmerplot (Assembly QC #2 & Synteny comparison)
---
| [MUMmer documentation](https://sourceforge.net/projects/mummer/) | Version | 4.0.0rc1 | 
|:---:|:---:|:---:|


## 08_Prokka (Annotation)
---
| [Prokka documentation](https://github.com/tseemann/prokka#invoking-prokka) | Version | 1.45-5b58020 | 
|:---:|:---:|:---:|

## 09_eggNOG-mapper (Annotation 2)
---
| [eggNOG-mapper documentation](https://github.com/eggnogdb/eggnog-mapper/wiki/) | Version | 2.1.9 | 
|:---:|:---:|:---:|

## 10_BWA (Mapping RNA to DNA Assembly)
---
| [BWA documentation](http://bio-bwa.sourceforge.net/bwa.shtml) | Version | 0.7.18 | 
|:---:|:---:|:---:|

## 11_HtSeq (Read counts)
---
| [HtSeq documentation](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count) | Version | 2.0.2 | 
|:---:|:---:|:---:|

## 12_BUSCO(QC for Assembly + Annotation)
---
| [BUSCO documentation](https://busco.ezlab.org/busco_userguide.html) | Version | 5.5.0 | 
|:---:|:---:|:---:|

## 13_DESeq2 (Differential Gene Expression)
---
| [DESeq2 documentation](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf) | Version | 1.44.0 | 
|:---:|:---:|:---:|


