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

```insert flowchart```


### Workflow flowchart
To ensure transparency throughout the workflow of the project over the coming weeks, the following flowchart was drafted (note: this wiki serves as a living documentation of the project and progress therein. As the current iteration is not set in stone, the below workflow may change in future iterations/revisions):

![Proj_Plan_FlowChart_bg](https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/c8cff934-1a2f-45e4-9a7f-85eab782f8e8)

### Timeline
The following timeline is proposed to ensure that project targets are met in a timely manner. This timeline may change in the future according to project completion/progress.

```insert timeline table here```

# Progress tracker
```insert table here```