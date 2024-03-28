# (1MB462) Genome Analysis Project: Investigating vancomycin resistance in *Enteroccus Faecium*.
---
## Overview
This is an independent project for the course [Genome Analysis](https://www.uu.se/en/study/syllabus?query=45635) at Uppsala University, Sweden (2024).

The work outlined herein is based on the study by [Zhang et al., (2017)](https://doi.org/10.1186/s12864-017-4299-9). The data used is a replicate of that explored in the study, with  possible modifications made - where appropriate - prior to assignment of the course project.

The project addresses the same concerns that are raised in the reference study, namely those surrounding an observed increase of antibiotic resistance in the nosocomial bacterium *E. faecium*, which disproportionately affects immunocompromised patients.

## Aims
Explicitly, the project is aimed towards realizing and re-exploring the work done by the authors of the reference study, while limiting discussion to the context of current bioinformatic methodologies, tools, a biological interpretations of the results, and whether the project outcome is able to reconfirm their findings. The main analyses completed within the project concern:
- Genome assembly on *E. faecium*
- Differential gene expression of *E. faecium* on human serum against a rich medium (brain-heart-infusion (BHI) broth) using RNA-seq data.
- Identification of genes that contribute to survival and growth in human serum using Tn-Seq Data. 

As the project is done in close consideration of the reference study, it is hypothesized that similar determinants are found for growth contribution of *E. faecium* to survive in a relative-oligotrophic environment (i.e., human serum).

## Study Data
Study data has been sourced from the publicly-available data of the reference study, and has been made available through the [UPPMAX HPC servers](https://www.uppmax.uu.se/). The majority of the computation performed, and software used, was hosted on this system.

Additionally, the type of data explored includes:
```insert table here```

## Software used
Software compatibility was ensured prior to the course project assignments, and software versions controlled through modular availability on the UPPMAX servers.

A total list of software used, and their application, can be found below:

| Analysis | Type | Software Installed | Tutorial |
|---|---|---|---|
| Reads Quality | Illumina | FastQC | [https://www.bioinformatics.babraham.ac.uk/projects/fastqc/](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) |
| Reads preprocesing | Illumina | Trimmomatic | [http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) |
| DNA assembly | Illumina | Spades | [https://github.com/ablab/spades](https://github.com/ablab/spades) |
| DNA assembly | PacBio/Nanopore | Canu | [https://canu.readthedocs.io/en/latest/tutorial.html](https://canu.readthedocs.io/en/latest/tutorial.html) |
| Assembly evaluation | Fasta | Quast | [https://sourceforge.net/projects/quast/](https://sourceforge.net/projects/quast/) |
| Assembly evaluation | MUMmerplot | MUMmerplot | [https://sourceforge.net/projects/mummer/](https://sourceforge.net/projects/mummer/) |
| Annotation | Bacteria | Prokka | [https://github.com/tseemann/prokka#invoking-prokka](https://github.com/tseemann/prokka#invoking-prokka) | 
| Annotation | All | eggNOGmapper | [https://github.com/eggnogdb/eggnog-mapper/wiki/](https://github.com/eggnogdb/eggnog-mapper/wiki/) | 
| Mapping | DNA & Bacterial RNA | BWA | [http://bio-bwa.sourceforge.net/bwa.shtml](http://bio-bwa.sourceforge.net/bwa.shtml) |
| Differential Expression | Count features | Htseq | [https://htseq.readthedocs.io/en/release_0.9.1/count.html#count](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count) |
| Differential Expression | Comparison | DESeq2 (R library) | [https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf) |

# Project Plan
---
### Data Management
Efficient management of the available data has been a strong argument towards indexing this course in a way that is manageable in the long run. 

Therefore, while subject to change, the following file structure will be adopted on the UPPMAX servers, which may not necessarily be equally reflected in the github repo (as only relevant code is pushed):

```
1MB462-GenomeAnalysis/
├── analyses
│   ├── 01_preprocessing
│   │   ├── fastqc_raw
│   │   ├── fastqc_trim
│   │   └── trimming_software
│   ├── 02_genome_assembly
│   └── 03_structural_assembly
├── code
├── data
│   ├── metadata
│   ├── raw_data
│   │   ├── genomics_data -> /proj/uppmax2024-2-7/Genome_Analysis/1_Zhang_2017/genomics_data
│   │   │   ├── Illumina
│   │   │   │   ├── E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
│   │   │   │   └── E745-1.L500_SZAXPI015146-56_2_clean.fq.gz
│   │   │   ├── Nanopore
│   │   │   │   └── E745_all.fasta.gz
│   │   │   └── PacBio
│   │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq.gz
│   │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq.gz
│   │   │       ├── m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq.gz
│   │   │       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq.gz
│   │   │       ├── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq.gz
│   │   │       └── m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq.gz
│   │   └── transcriptomics_data -> /proj/uppmax2024-2-7/Genome_Analysis/1_Zhang_2017/transcriptomics_data
│   │       ├── RNA-Seq_BH
│   │       │   ├── trim_paired_ERR1797972_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797972_pass_2.fastq.gz
│   │       │   ├── trim_paired_ERR1797973_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797973_pass_2.fastq.gz
│   │       │   ├── trim_paired_ERR1797974_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797974_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797972_pass_1.fastq.gz
│   │       │   ├── trim_single_ERR1797972_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797973_pass_1.fastq.gz
│   │       │   ├── trim_single_ERR1797973_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797974_pass_1.fastq.gz
│   │       │   └── trim_single_ERR1797974_pass_2.fastq.gz
│   │       ├── RNA-Seq_Serum
│   │       │   ├── trim_paired_ERR1797969_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797969_pass_2.fastq.gz
│   │       │   ├── trim_paired_ERR1797970_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797970_pass_2.fastq.gz
│   │       │   ├── trim_paired_ERR1797971_pass_1.fastq.gz
│   │       │   ├── trim_paired_ERR1797971_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797969_pass_1.fastq.gz
│   │       │   ├── trim_single_ERR1797969_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797970_pass_1.fastq.gz
│   │       │   ├── trim_single_ERR1797970_pass_2.fastq.gz
│   │       │   ├── trim_single_ERR1797971_pass_1.fastq.gz
│   │       │   ├── trim_single_ERR1797971_pass_2.fastq.gz
│   │       │   └── untrimmed
│   │       │       ├── ERR1797969_pass_1.fastq.gz
│   │       │       ├── ERR1797969_pass_2.fastq.gz
│   │       │       ├── ERR1797970_pass_1.fastq.gz
│   │       │       ├── ERR1797970_pass_2.fastq.gz
│   │       │       ├── ERR1797971_pass_1.fastq.gz
│   │       │       └── ERR1797971_pass_2.fastq.gz
│   │       ├── Tn-Seq_BHI
│   │       │   ├── trim_ERR1801012_pass.fastq.gz
│   │       │   ├── trim_ERR1801013_pass.fastq.gz
│   │       │   └── trim_ERR1801014_pass.fastq.gz
│   │       ├── Tn-Seq_HSerum
│   │       │   ├── trim_ERR1801009_pass.fastq.gz
│   │       │   ├── trim_ERR1801010_pass.fastq.gz
│   │       │   └── trim_ERR1801011_pass.fastq.gz
│   │       └── Tn-Seq_Serum
│   │           ├── trim_ERR1801006_pass.fastq.gz
│   │           ├── trim_ERR1801007_pass.fastq.gz
│   │           └── trim_ERR1801008_pass.fastq.gz
│   └── trimmed_data
└── README.md

```


### Workflow flowchart
To ensure transparency throughout the workflow of the project over the coming weeks, the following flowchart was drafted (note: this wiki serves as a living documentation of the project and progress therein. As the current iteration is not set in stone, the below workflow may change in future iterations/revisions):

![Proj_Plan_FlowChart_bg](https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/1831b4c4-4b2d-498f-ab2f-ed25ff4968d3)


### Timeline
The following timeline is proposed to ensure that project targets are met in a timely manner. This timeline may change in the future according to project completion/progress.

| Completed | Date | Action | Time Budget | Tools | System |
|:---:|---|---|---|---|---|
|| 2024/03/28 - 2024/04/29 | Pre-planning | 2d | [Microsoft Visio](https://www.microsoft.com/en-us/microsoft-365/visio/flowchart-software) | Local |
|| 2024/03/30 - 2024/04/01 | QC + Raw data preprocessing + post-preprocessing QC | 3d | Trimmomatic, FastQC | UPPMAX |
|| 2024/04/02 - 2024/04/04 | (DNA) Assembly + QC | 3d | Spades, Canu, (QC) Quast, (QC) MUMmerplot | UPPMAX |
|| 2024/04/05 - 2024/04/07 | Syteny Comparison | 3d | MUMmerplot, 1 other (TBD) | Local |
|| 2024/04/09 - 2024/04/10 | (DNA) Annotation + QC | 2d | Prokka, eggNOGmapper | UPPMAX |
|| 2024/04/11 - 2024/04/12 | (RNA > DNA Mapping) Aligner | 2d | BWA | UPPMAX |
|| 2024/04/13 - 2024/04/17 | Differential Gene Expression | 5d | HtSeq, DESeq2 | UPPMAX, Local |
|| 2024/04/22 - 2024/04/24 | Plasmid Identification | 2d | NA | Local |
|| 2024/04/25 - 2024/04/26 | SNP Calling | 2d | NA | Local |
|| 2024/04/27 - 2024/04/30 | Antibiotic Resistance | 4d | NA | Local |
|| 2024/05/01 - 2024/05/12 | Buffer time \| flex time \| additional analysis of results | 12d | NA | UPPMAX, Local |
|| 2024/05/15 - 2024/05/19 | Build Presentation | 5d | Powerpoint | Local 