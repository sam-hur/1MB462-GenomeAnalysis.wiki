# Read preprocessing

## [00_FastQC](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/00_fastqc.sh)

| [FastQC Documentation](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | Version | 0.11.9 | 
|:---:|:---:|:---:|

When genome data has been extracted and put through a lab for sequencing, the resulting nucleotide basepair reads are available for processing. As part of the preprocessing pipeline, upon receiving this data, we first need to check the quality of the reads in order to infer what preprocessing methods are appropriate to perform. A popular software used for quality control on freshly sequenced (trimmed/untrimmed) data is `FastQC`. By using FastQC, we may input `.bam`, `.sam`, or fastq formats (`.fastq`, `.fq`) in order to retrieve the relevant quality scores for the read.  Moreover, it is able to provide insight into the particular adapters used when working with Illumina reads, which is useful for library selection for the subsequent trimming of these adapters, which itself is commonly the next step in the pipeline process.

___Results: Initial QC___
The initial QC revealed a high quality read on both ends of the Illumina paired sequences, where it passed all the descriptive tests from the software. However, PacBio reads showed a lower overall quality in their reads (see Figure 1b below)



<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;" align="center"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/167ff9b8-d821-427b-a280-3efa6730b1ad" width="200" height="300"> <br />
Figure 1a: Test summary results for FastQC for the Illumina Reads (Pre-Trim), indicating high quality reads.
</td>
    <td style="border: none;" align="center"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/95bf28cd-7851-4a6c-8c39-e6b6ea41b3de" width="200" height="300"/> <br />
Figure 1b: Test summary results for FastQC for the PacBio Reads, indicating multiple failed regions within the subreads.
</td>
  </tr>
</table>

<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/55cf2fd0-9237-4091-9bd5-281c9332b3b8">
Figure 2a: Quality scores for FastQC for the Illumina Reads (Pre-Trim), indicating high quality reads.
</td>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/6b14ac38-8efd-4257-8653-7355fd68876a">
Figure 2b: Quality scores for FastQC for the PacBio Reads, indicating low quality subreads.
</td>
  </tr>
</table>




## [01_Trimmomatic](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/01_trimmomatic.sh)

| [Trimmomatic Documentation](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) | Version| 0.39 | 
|:---:|:---:|:---:|

`Trimmomatic` is a tool used for preprocessing the resulting reads from Illumina Next-Generation Sequencing (NGS) data. The following script was ran to perform trimming on the genomics data of the Illumina reads.

```
Il1=$illumina_base/"E745-1.L500_SZAXPI015146-56_1_clean.fq.gz"
Il2=$illumina_base/"E745-1.L500_SZAXPI015146-56_2_clean.fq.gz"

P1="$out/trimmed_data/Illumina_trimmed_1P.fq"
U1="$out/trimmed_data/Illumina_trimmed_1U.fq"
P2="$out/trimmed_data/Illumina_trimmed_2P.fq"
U2="$out/trimmed_data/Illumina_trimmed_2U.fq"

java -jar $TRIMMOMATIC_ROOT/trimmomatic.jar \
PE -threads 2 -phred64 $Il1 $Il2 $P1 $U1 $P2 $U2 \
ILLUMINACLIP:"$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa":2:30:7 \
SLIDINGWINDOW:5:20 \
> $out/trimmed_data/log.out

```


The table below showcases the common paremeter fields and their respective descriptions used in running this software.
- `-phred64`: Convert quality scores to Phred-64
- `PE`: Specifies that our reads are paired-end reads
- `Il1` and `Il2` are input files
- `P1`, `U1`, `P2` and `U2` are the output files
- `ILLUMINACLIP`: Cut adapter and other illumina-specific sequences from the read.
    - the `TruSeq3` adapter was used with the paired-end configuration using a `2:3:7` parameter. These values represent the seed mismatches allowed, palindrome clip threshold, and simple clip threshold, respectively. However, because Illumina sequences did not have adapters and came pre-trimmed.
- `SLIDINGWINDOW:5:20` performs sliding window trimming, trimming bases if the average quality within a window of 5 bases falls below 20.
In addition to providing a trimmed output, the use of `trimmomatic` helps inform us of the total loss of reads or the survival rate post-trim.


## [02_FastQC (on Trimmed Data)](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/02_fastqc_post_trim.sh)

Following the same logic as previously mentioned, we can use `FastQC` for a comparative view on the descriptive differences between pre-trimmed and the now-trimmed data quality. By removing low-quality bases and regions, the overall quality of the read improves, which can lead to better downstream analysis results. Per the images below, trimming resulted in a slight improvement on the quality of our Illumina reads.

<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/00f16722-1e91-4a73-8383-88b7141c6fd5">
<td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/93dcbf59-e0cf-4ad3-a550-7fc11d84b501">
  </tr>
<tr>
<td style="border:none;" colspan="2"> Figure 3a: example of paired (left) and unpaired (right) results on one of the Illumina reads after trimmomatic.
</tr>
</table>

<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/55cf2fd0-9237-4091-9bd5-281c9332b3b8">
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/00f16722-1e91-4a73-8383-88b7141c6fd5">
  </tr>
<tr>
<td style="border:none;" colspan="2"> Figure 3b: Comparison of the pre-trimmed Illumina data per Figure 2a (left) and the paired trimmed data (right), showing a marginal improvement to sequence quality after trimming. This is because the Illumina data was already preprocessed, its adapters having been removed before starting this project.
</tr>
</table>


## [03_MultiQC](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/03_multiqc.sh)

|[MultiQC documentation](https://multiqc.info/docs/) | Version| 1.12 | 
|:---:|:---:|:---:|


MultiQC is a tool used to aggregate all quality reports into a single interface for a centralized overview, including access to all of the relevant report of the QC software(s) used (i.e., `FastQC` in our case). The figure below depicts the interface, and while this interface offers us an alternative insight and provides an easy point for comparative analysis of the QC of the different reads, it does not in itself add additional functionality beyond this.

![image](https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/571cad3f-b62c-4f08-9abe-da40180c642d)
Figure 4: A screenshot of the landing page of the MultiQC web interface, which acts as an aggregate to combine other QC reports into a singular access point. 


# Assembly
Following an initial assessment of the NGS data quality scores pre- and post- trim and preprocessing of the read data, it is time to assemble the fragmented reads into a single assembly representing the sampled genome. Several software packages are available to meet this purpose, and assemblers may have varying performance based on the complexity and nature of the input data (e.g., the complexity of the genome being analyzed). For the purpose of this project, two *de novo* assemblers were elected for the job: `Flye` and `SPAdes`.


## [04_Flye](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/04_flye.sh)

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

The outputs of this assembler contain several files and folders pertaining to the assembly, most notable among them:
- `assembly.fasta` is the actualized assembly for the bacterial genome, and includes the nucleotide sequence information pertaining to its contigs.
- `assembly_graph.gfa` shows the features for the assembler, and can be visualized using tools such as `Bandage`
- `assembly_info.txt` is a file that provides information on the contigs using a tab delimited dataset in text format.
- `flye.log` text file provides a rundown of the execution flow and insight into the assembly statistics.
- `params.json` contains information on parameter-specific values used during the assembly run.


## [05_SPAdes](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/05_spades.sh)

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

Similar to Flye, it outputs a dense file tree with comparable files such as including graphs (e.g., `assembly_graph.fastg`, `assembly_graph_after_simplification.gfa` and `assembly_graph_with_scaffolds.gfa`). Here, the `contigs.fasta` provides us with our assembled genome and information related to the individual contigs in FASTA format. We also obtain information on the contig paths, where each contig has been considered a node in a network, and like Flye there is a `params.txt` folder specifying the execution parameters.


## [06_QUAST (Quality Assessment Tool for Genome Assemblies)](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/06_assemblyQC_quast.sh)

| [QUAST documentation](https://sourceforge.net/projects/quast/) | Version | 5.0.2 | 
|:---:|:---:|:---:|

As implied by the name, `QUAST` is a software targeted towards quality assessment for genome assemblies. It provides a visual interface through means of a basic report (see Figure 5 below) and further insight through the icarus contig browser.

<img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/a845cb20-54bf-4022-a94a-bb8ab6c47299" width="200" height="300"/> <br />
Figure 5: A snapshot of the basic report from QUAST.


## [07_MUMmerplot (+ Synteny comparison)](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/07_assemblyQC_mummerplot.sh)
---
| [MUMmer documentation](https://sourceforge.net/projects/mummer/) | Version | 4.0.0rc1 | 
|:---:|:---:|:---:|

`MUMmer`, and by extension its utility script, `MUMmerplot`, provide a dual benefit in that is a useful tool for performing QC on a completed assembly, but also helps show synteny between the assembly and a reference genome. `MUMmerplot` is a dot plot of the alignment between the assembled genome and that of a reference genome, and is ran on the output of running the `nucmer` script. To this end, we obtained both a reference genome from the NCBI database and GenBank, although only the former was used for downstream analysis. The below shows the command script used in running the module.

Performed on the `Flye` assembly:
```
nucmer -p $out/nucmer.flye $ref1 $assembly
delta-filter -1 $out/nucmer.flye.delta > $out/filtered_alignments.flye.delta
mummerplot --png -p mummerplot.flye $out/filtered_alignments.flye.delta 
mv mummerplot.* $out
```

Performed on the `SPAdes` assembly:
```
nucmer -p $out/nucmer.spades $ref1 $assembly2
delta-filter -1 $out/nucmer.spades.delta > $out/filtered_alignments.spades.delta
mummerplot --png -p mummerplot.spades $out/filtered_alignments.spades.delta 
mv mummerplot.* $out
```

Per the above code snippets, the output plot is painted in PNG format, and can be observed in Figure 6. In Figure 6, it is apparent that Flye has provided a higher quality assembly. Whilst additional parameter tuning and assembly optimization (e.g., via tools such as `Pilon`) could have made SPAdes a much stronger assembly model, these steps were not pursued within the timeframe of the project, and therefore later downstream analysis is done using the Flye assembly.

<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/f51ee566-7f38-4294-9ac1-c0c1c2c5adc8">
<td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/3764ee3a-0aec-4076-873a-36551e704759">
  </tr>
<tr>
<td style="border:none;" colspan="2"> Figure 6: example of the Flye assembly (left) and the SPAdes assembly (right) mapped against the NCBI reference genome. The length of alignment of the dotplot between the two genomes shows areas of inverted reads (negative slope) or identical reads (positive slope). As can be seen from the diagrams, the Flye assembly provides a much higher quality assembly that's truer to the reference genome, and shows large regions of synteny between both assembled genomes. The SPAdes assembly was considered too sparse to perform reliable annotation on, so only the Flye assembly was considered for further downstream analysis.
</tr>
</table>


# Annotation
Now that an assembly has been selected for, and its quality assessed to be satisfactory, we move on to Annotation. The annotation step is a pivotal moment within the genome analysis roadmap, where we at last may view each contig within the assembly to associate genes within it, as well as their locations. It also provides insight for other features, such as other coding elements.

For annotation, `Prokka` was mainly used, although annotation was also performed using `eggNOG-mapper` as a supporting tool. 

## [08_Prokka](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/08_annotation_Prokka.sh)

| [Prokka documentation](https://github.com/tseemann/prokka#invoking-prokka) | Version | 1.45-5b58020 | 
|:---:|:---:|:---:|

Prokka is an extremely efficient annotation tool for identifying e.g., genes in bacterial, archaeal and viral genomes.

The following commands were supplied in obtaining a working annotation from `Prokka`:

```
prefix1=prokka.flye
out=$out/annotations/Prokka
mkdir $out/flye

# Flye assembly
prokka --force --outdir $out/flye --prefix $prefix1 \
    --usegenus --genus Enterococcus --species faecium \
    --kingdom Bacteria --gram pos --strain E745 \
    $assembly
```

where:
- `--force` ensures that existing files are overwritten upon re-run.
- `--outdir` specifies the output directory
- `--prefix` specifies the prefix prepended onto each output file
- `--usegenus` tells the software to perform annotation on the genus level
- `--genus` flags the genus to which the genome belongs, and is a prerequisite for the previous flag.
- `--kingdom` ensures that the correct library is used for annotation
- `--gram` specifies whether the input bacterial genome is gram positive or gram negative. 
- `--strain` provides context for annotating according to the specific bacterial strain under investigation. 
- `$assembly` refers to the path for our chosen assembly (`Flye`)

## [09_eggNOG-mapper](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/09_annotation_EggNOG-mapper.sh)

| [eggNOG-mapper documentation](https://github.com/eggnogdb/eggnog-mapper/wiki/) | Version | 2.1.9 | 
|:---:|:---:|:---:|

The eggNOG-mapper is self-described as a fast genome-wide functional annotation tool through orthology assignment on its own database, although it's worth noting that runtime with this software was inferior to `Prokka` for the bacterial genome under investigation.

```
prefix1=eggNOG.flye
out=$out/annotations/eggNOG-mapper
mkdir $out/spades $out/flye

emapper.py \
    -i $assembly \
    --override \
    --itype genome \
    -o $prefix1
    --output_dir $out \
```

where: 
- `-i` is the input flag, which specifies the assembly
- `--override` specifies that new files should overwrite existing files, rather than throw an error
- `--itype` speficies the type of annotation to use (e.g., protein, genome)
- `-o` is simply the output flag, which perhaps confusingly accepts a prefix to prepend generated files with.
- `--output_dir` specifies the directory to write files to

# Mapping
Now that we have annotated our assembly, it was time to map the RNA-seq data to the assembled genome (via `Flye`) for eventual differential gene expression analysis.



## [10_BWA](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/10_mapping_BWA.sh)

| [BWA documentation](http://bio-bwa.sourceforge.net/bwa.shtml) | Version | 0.7.18 | 
|:---:|:---:|:---:|

Mapping of the RNA-seq data onto the assembly was done exclusively using the Burrows-Wheeler Aligner (`bwa`). This package consists of three algorithm, although the `BWA-MEM` was the algorithm employed as it is newer and has thus become the recommended go-to. Using this package required some previous file handling, and some additional steps considered. The below script was used to successfully run the software.

```
RNA_base=$base_dir/raw_data/transcriptomics_data
rna_refBH=${RNA_base}/RNA-seq_BH
rna_refSerum=${RNA_base}/RNA-seq_Serum/*.fastq.gz
out=$target_dir


declare -A RNA_ids  # id of sample pairs e.g., trim_paired_ERR1797971_pass_1 + trim_paired_ERR1797971_pass_2

RNA_cats=("RNA-Seq_BH" "RNA-Seq_Serum")
for f in "${RNA_cats[@]}"; do
	files=$(ls $RNA_base/$f/trim_paired_*_pass_*.fastq.gz | sort)

	for file in $files; do
		err_id=$(basename "$file" | grep -oE 'ERR[0-9]+')
		RNA_ids["$err_id"]+=" $file"  # space adds a seperator
	done
done

bwa index $assembly  # create db
for key in "${!RNA_ids[@]}"; do  # for each key:value(filepaths) pair do:
	values="${RNA_ids[$key]}"
	prefix="$(basename $(dirname $values[0]))_$key.mapped"
	echo $prefix

	bwa mem -t $t $assembly $values > $SNIC_TMP/$prefix.sam
	samtools view -bS $SNIC_TMP/$prefix.sam -bo $SNIC_TMP/$prefix.bam
	samtools sort $SNIC_TMP/$prefix.bam -o $out/$prefix.sorted.bam
	samtools index $out/$prefix.sorted.bam -o $out/$prefix.sorted.bam.bai
done
```

This script explores the following workflow:
1. Each RNA file is handled into a list of key:value pairs, where the key is their ERR id, and the value is the corresponding filepath. This helps ensure we're going to be aligning the RNA-seq data of each sample programmatically. 
2. A FM-indexed database has to be created (`bwa index $assembly`) using the reference genome (our assembly)
3. Next, the -MEM algorithm is invoked using the `mem` command, and the two are aligned. Outputs of this file are directed using the `>` key. Because these are in `.sam` format, and large, they are written to a temporary file to prevent clutter on our workspace.  Additionally, the `-t` flag represents the total threadcount/number of cores.
4. `samtools` is used to convert `.sam` to the binary equivelant `.bam`, conserving greatly on space.
5. `samtools` is then used to sort the `.bam` files. These are saved locally within the workspace, as they are now sufficiently small in filesize not to cause any concern.
6. `samtools` is also used to provide a complimentary index for the `.bam` outputs, which have the `.bai` suffix concatenated to them for recognition by `HtSeq` in later analysis. These, too, are stored within the workspace at the same level as the previous `.bam` files created in step 5.



# [11_HtSeq](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/11_read_count_HtSeq.sh)

| [HtSeq documentation](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count) | Version | 2.0.2 | 
|:---:|:---:|:---:|

HtSeq is a package in Python package containing the utility script `htseq-count`, which - as the name suggests - counts feature data in annotated reads. This data, subsequently, can be used in performing differential gene expression using R.

The following script snippet shows the execution logic used to invoke the `htseq-count` algorithm. 
For more context regarding the loop condition, it might be useful to review the previously discussed [BWA](#10_BWA) Section.
```
mkdir -p $out/read_counts/ht_seq2
prokka=$out/annotations/Prokka/flye/prokka_flye.gff

for f in $out/mapping/bwa/*.sorted.bam; do
	filename=$(echo $(basename $f) | cut -d'.' -f1)
	htseq-count -r pos -s no -t CDS --idattr=ID $f <(sed '/^##FASTA/Q' $prokka) >  "$out/read_counts/ht_seq2/${filename}_readcount.out"
done
```

where:
- `-r pos`- Per the documentation linked above, "*for paired-end data, the alignment have to be sorted either by read name or by alignment position. If your data is not sorted, use the samtools sort function of samtools to sort it. Use this option, with name or pos for <order> to indicate how the input data has been sorted.*"
- `-s no` - Whether or not the input data is from a strand-specific assay
- `-t CDS` - the feature type found in the feature file (`.gft` | `.gff`). This could be exon, gene, or in our case, Coding DNA sequence (CDS) - as confirmed by the feature file generated from `Prokka`.
- `--idattr=ID` - the ID key attribute, which may vary between softwares and the nature of the data. For our bacterial data, it was ID.
- `$f` - the input file path
- `<(sed '/^##FASTA/Q' $prokka)` - Our annotation file to be positioned at `<`. Before using this as input, we remove the FASTA header info programmatically from our `Prokka` annotation to ensure compatibility with invoking the software. Keeping it in will result in an error.
- `> ...` - writes the output to the specified path

# [12_BUSCO](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/12_QS_Assembly-Annotation_Busco.sh)

| [BUSCO documentation](https://busco.ezlab.org/busco_userguide.html) | Version | 5.5.0 | 
|:---:|:---:|:---:|

Admittingly, this was more of an afterthought as I was not yet aware of the BUSCO software, which can be used as a quality control measure for the assembly and annotation. These have been individually revised in previous steps, but BUSCO provides an additional supportive layer to assess the quality of the previous upstream jobs. Both assemblies (`SPAdes` and `Flye`), as well as the reference genome, were considered for this software. However, since the `Flye` proved to be a better assembly (See [the previous MUMmer Section](#07_MUMmerplot (+ Synteny comparison))), discussion will be limited to this assembler and the `Prokka` annotation of it.

```
run_busco () {
    mode="${3:-genome}"
    busco -i $1 -o $2 -l $BUSCO_LINEAGE_SETS/bacteria -m $mode -c $t \
    --out_path $out/busco \
    --download_path $out/busco \
    --force
}

# ---- Flye
prefix=flye.busco
run_busco $assembly $prefix
cp -r $out/busco/$prefix $out/assemblies_QC

# ---- Prokka
prefix=prokka.flye.busco
run_busco $out/annotations/Prokka/flye/prokka.flye.faa $prefix proteins  # note that $1 is the amino acid `.faa` file.
cp -r $out/busco/$prefix $out/annotations_QC
```

There are a few things to unpack here, as I decided to wrap the main BUSCO execution in a function for simplified invocation of the algorithm, as there was a high degree of repeatability in making multiple calls. This way, $3 (the third argument passed in the functional call) was defaulted to `genome` when not provided (null), otherwise the provided alternative would be substituted (i.e., during the annotation call). 

For the `busco` invocation:
- `-i` - input file
- `-o` - output prefix to be prepended to each output file
- `-l` - What lineage database to use
- `-m` - specifies the mode to use at runtime
- `-c` - the number of cores on which to distribute the workload
- `--out_path` - the output directory to write the files to \
- `--download_path` - sets the directory for downloading BUSCO datasets \
- `--force` - force the run and override existing files, if required.

Since the function call was aimed at re-usability, a move of all BUSCO related outputs is scripted following each call to the custom function to ensure that the return files are placed in the desired output directory.

Output for BUSCO:
<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/e9c4968c-8645-485e-aff5-1eabd2e1ff4a">
<td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/acecf6f9-8b9c-4f53-90e0-1723f646e687">
  </tr>
<tr>
<td style="border:none;" colspan="2"> Figure 7: BUSCO scores for the `Flye` Assembly (left), performed using the `genome` mode. Additionally presented are the `Prokka` annotation quality report (right), which was performed using the `protein` mode. 
</tr>
</table>


# [13_DESeq2 (Differential Gene Expression)](https://github.com/sam-hur/1MB462-GenomeAnalysis/blob/main/code/DGE.R)

| [DESeq2 documentation](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf) | Version | 1.44.0 | 
|:---:|:---:|:---:|

`DESeq2` is a descriptive statistical package for plotting and assessing differential gene expressions (DGEs) and the quality, thereby facilitating further independent downstream analysis from its outputs. A complete, descriptive walk-through tutorial is provided in the documentation found above, so discussion here will be limited to the results of the analysis. A heatmap (using `pheatmap`) can be viewed in Figure 8 below or you may turn to Table 1 for information on the matching genes. 

<table style="border-collapse: collapse; border: none;">
  <tr>
     <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/2e3cd8ae-5f02-440f-ba19-538c4aa0721b">
     <br />
     Figure 8. A heatmap showcasing the significant (`padj < 0.01`) differential expression genes, denoted by their Prokka ID (as indicated by the `INEALPGP_*` labels).
  </tr>
</table>

Table 1: View of the most significant upregulated (`↑`) or downregulated (`↓`) genes with respect to the control (Serum) vs. treatment condition (BHI), where their prokka id has been makkes to the Gene ID (e.g., through RefSeq), as well as the type and description. All annotated results are coding sequence (CDS) types. Genes left blank could not be located on the NCBI database.

|  | ↑↓ | Prokka ID | Gene ID | Gene | Description |
|---|:--:|:---|:---|:---|:---|
| 1 | ↑ | INEALPGP_00986 | [`RefSeq:YP_005355483.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005355483.1?report=genpept) |  | oligopeptide ABC superfamily ATP binding cassette transporter, binding protein |
| 2 | ↑ | INEALPGP_00988 | [`RefSeq:YP_005355481.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005355481.1?report=genpept) | opp3b | oligopeptide ABC superfamily ATP binding cassette transporter, membrane protein |
| 3 | ↑ | INEALPGP_02382 | [`RefSeq:YP_005354315.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354315.1?report=genpept) | purC | Phosphoribosylaminoimidazole-succinocarboxamide synthase |
| 4 | ↑ | INEALPGP_02383 | [`RefSeq:YP_005354314.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354314.1?report=genpept) | purS | phosphoribosylformylglycinamidine synthase subunit PurS |
| 5 | ↑ | INEALPGP_02384 | [`RefSeq:YP_005354313.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354313.1?report=genpept) | purQ | Phosphoribosylformylglycinamidine synthase I |
| 6 | ↑ | INEALPGP_02385 | [`RefSeq:YP_005354312.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354312.1?report=genpept) | purL | Phosphoribosylformylglycinamidine synthase II |
| 7 | ↑ | INEALPGP_02386 | [`RefSeq:YP_005354311.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354311.1?report=genpept) | purF | Amidophosphoribosyltransferase |
| 8 | ↑ | INEALPGP_02387 | [`RefSeq:YP_005354310.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354310.1?report=genpept) | purM | Phosphoribosylformylglycinamidine cyclo-ligase |
| 9 | ↑ | INEALPGP_02388 | [`RefSeq:YP_005354309.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354309.1?report=genpept) | purN | Phosphoribosylglycinamide formyltransferase |
| 10 | ↑ | INEALPGP_02389 | [`RefSeq:YP_005354308.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354308.1?report=genpept) | purH | bifunctional purine biosynthesis protein PurH |
| 11 | ↑ | INEALPGP_02390 | [`RefSeq:YP_005354307.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354307.1?report=genpept) | purD | Phosphoribosylamine--glycine ligase |
| 12 | ↑ | INEALPGP_02443 | `NA` | CDS | Hypothetical Protein |
| 13 | ↑ | INEALPGP_02651 | [`RefSeq:YP_005354680.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354680.1?report=genpept) |  | short chain dehydrogenase/reductase family oxidoreductase |
| 14 | ↑ | INEALPGP_02654 | [`RefSeq:YP_005354683.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354683.1?report=genpept) |  | glycosyl transferase family protein |
| 15 | ↑ | INEALPGP_02655 | [`RefSeq:YP_005354684.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354684.1?report=genpept) |  | glycosyl transferase family protein |
| 16 | ↓ | INEALPGP_00539 | [`RefSeq:YP_005353686.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005353686.1?report=genpept) |  | sodium/galactoside symporter |
| 17 | ↓ | INEALPGP_00657 | [`RefSeq:YP_005353809.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005353809.1?report=genpept) |  | putative lysine decarboxylase |
| 18 | ↓ | INEALPGP_02133 | [`RefSeq:YP_005354525.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354525.1?report=genpept) |  | acyl carrier protein |
| 19 | ↓ | INEALPGP_02134 | [`RefSeq:YP_005354524.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354524.1?report=genpept) | fabD | Malonyl CoA-acyl carrier protein transacylase |
| 20 | ↓ | INEALPGP_02135 | [`RefSeq:YP_005354523.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354523.1?report=genpept) | fabG | 3-oxoacyl-ACP reductase |
| 21 | ↓ | INEALPGP_02136 | [`RefSeq:YP_005354522.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354522.1?report=genpept) | fabF | beta-ketoacyl-acyl-carrier-protein synthase II |
| 22 | ↓ | INEALPGP_02137 | [`RefSeq:YP_005354521.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354521.1?report=genpept) | accB | acetyl-CoA carboxylase, biotin carboxyl carrier protein |
| 23 | ↓ | INEALPGP_02138 | [`RefSeq:YP_005354520.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354520.1?report=genpept) | fabZ | (3R)-hydroxymyristoyl-[acyl carrier protein] dehydratase |
| 24 | ↓ | INEALPGP_02139 | [`RefSeq:YP_005354519.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354519.1?report=genpept) |  | acetyl-CoA carboxylase, biotin carboxylase subunit |
| 25 | ↓ | INEALPGP_02140 | [`RefSeq:YP_005354518.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354518.1?report=genpept) | accD | acetyl-CoA carboxylase, carboxyl transferase subunit beta |
| 26 | ↓ | INEALPGP_02141 | [`RefSeq:YP_005354517.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354517.1?report=genpept) | CDS | acetyl-CoA carboxylase, carboxyl transferase subunit alpha |
| 27 | ↓ | INEALPGP_02621 | [`RefSeq:YP_005354078.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354078.1?report=genpept) | ahpC | alkyl hydroperoxide reductase subunit C |
| 28 | ↓ | INEALPGP_02769 | [`RefSeq:YP_005354860.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354860.1?report=genpept) |  | PTS system fructose-specific transporter subunit IIABC |
| 29 | ↓ | INEALPGP_02770 | [`RefSeq:YP_005354861.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354861.1?report=genpept) | pfkB | hexose kinase |
| 30 | ↓ | INEALPGP_02771 | [`RefSeq:YP_005354862.1`](https://www.ncbi.nlm.nih.gov/protein/YP_005354862.1?report=genpept) |  | DeoR-like helix-turn-helix protein |


A total of 10 genes found held overlap with the work depicted in [Zhang et al., 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9). These are:
- `↓ ` *fabD*, `↓` *fabF*, `↓` *accB*, `↓` *accD*, `↑` *purL*, `↑` *purM*, `↑` *purN*, `↑` *purH*, `↑` *purD*, `↓` *ahpC*

Table 2: Exploring the gene ontology of the genes outlines in *Table 1*, this table outlines the functional importance of the gene and its significance to *E. faecium*:
<table>
  <thead>
    <tr>
      <th></th>
      <th>↑↓</th>
      <th>Gene</th>
      <th>Function</th>
      <th>Significance to <em>E. faecium</em></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="5" align="center">Genes common with <a href="https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9">Zhang et al., 2017</a></td>
    </tr>
    <tr>
      <td>1</td>
      <td>↓</td>
      <td>fabD</td>
      <td>Involved in fatty acid biosynthesis</td>
      <td>Downregulation indicates decreased membrane synthesis, limitng cell growth and division, possibly due to an increase of lipids available in the Serum</td>
    </tr>
    <tr>
      <td>2</td>
      <td>↓</td>
      <td>fabF</td>
      <td>Catalyzes an essential step in fatty acid elongation</td>
      <td>Downregulation limits the same processes as <i>fabD</i></td>
    </tr>
    <tr>
      <td>3</td>
      <td>↓</td>
      <td>accB</td>
      <td>Critical in the carboxylation of acetyl-CoA to malonyl-CoA, a key step in fatty acid synthesis.</td>
      <td>Downregulation indicates an decreased need for fatty acid production</td>
    </tr>
    <tr>
      <td>4</td>
      <td>↓</td>
      <td>accD</td>
      <td>Another subunit of acetyl-CoA carboxylase complex, involved in fatty acid synthesis</td>
      <td>Same implication as in <i>accB</i></td>
    </tr>
    <tr>
      <td>5</td>
      <td>↑</td>
      <td>purL</td>
      <td>Enzyme in purine biosynthesis</td>
      <td>Indicates increased nucleotide synthesis</td>
    </tr>
    <tr>
      <td>6</td>
      <td>↑</td>
      <td>purM</td>
      <td>Part of the purine biosynthesis pathway</td>
      <td>Upregulation shows increased purine synthesis demand</td>
    </tr>
    <tr>
      <td>7</td>
      <td>↑</td>
      <td>purN</td>
      <td>Another enzyme in the purine synthesis pathway.</td>
      <td>Upregulation shows increased demand for nucleotide production</td>
    </tr>
    <tr>
      <td>8</td>
      <td>↑</td>
      <td>purH</td>
      <td>Catalyzes the last two steps in the *de novo* purine biosynthesis pathway</td>
      <td>Upregulation suggests an overall increase in purine nucleotide synthesis</td>
    </tr>
    <tr>
      <td>9</td>
      <td>↑</td>
      <td>purD</td>
      <td>Involved in an early step of purine biosynthesis</td>
      <td>Indicates high nucleotide synthesis activity</td>
    </tr>
    <tr>
      <td>10</td>
      <td>↓</td>
      <td>ahpC</td>
      <td>Involved in oxidative stress response, reducing peroxides</td>
      <td>Downregulation suggests decreased oxidative stress</td>
    </tr>
    <tr>
      <td colspan="5" align="center">Genes not in <a href="https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9">Zhang et al., 2017</a></td>
    </tr>
    <tr>
      <td>11</td>
      <td>↑</td>
      <td>opp3b</td>
      <td>Involved in the uptake of oligopeptides from the environment</td>
      <td>Upregulation could enhance nutrient acquisition and adaptation to nutrient-poor environments</td>
    </tr>
    <tr>
      <td>12</td>
      <td>↓</td>
      <td>fabG</td>
      <td>Part of the fatty acid synthesis pathway</td>
      <td>Downregulation suggests a decreased membrane lipid production, used in cell growth and division</td>
    </tr>
    <tr>
      <td>13</td>
      <td>↓</td>
      <td>fabZ</td>
      <td>Another enzyme in the fatty acid biosynthesis pathway</td>
      <td>Downregulation indicates a decrease fatty acid synthesis enzymes, which are essential for maintaining cell membrane integrity</td>
    </tr>
    <tr>
      <td>14</td>
      <td>↑</td>
      <td>purC</td>
      <td>Involved in purine biosynthesis</td>
      <td>Upregulation may indicate a high demand for nucleotides for DNA replication and repair</td>
    </tr>
    <tr>
      <td>15</td>
      <td>↑</td>
      <td>purS</td>
      <td>Part of the purine biosynthesis pathway</td>
      <td>As with <i>purC</i>, upregulation signals an increased need for nucleotides</td>
    </tr>
    <tr>
      <td>16</td>
      <td>↑</td>
      <td>purQ</td>
      <td>Involved in purine biosynthesis</td>
      <td>Indicates a demand for increased nucleotide synthesis</td>
    </tr>
    <tr>
      <td>17</td>
      <td>↑</td>
      <td>purF</td>
      <td>Involved in purine biosynthesis</td>
      <td>Upregulation indicates a likely increase in demad for purine production</td>
    </tr>
    <tr>
      <td>18</td>
      <td>↓</td>
      <td>pfkB</td>
      <td>Catalyzes the phosphorylation of fructose-6-phosphate to fructose-1,6-bisphosphate in glycolysis</td>
      <td>Downregulation shows a shift in metabolic strategy by reducing the reliance on glycolysis for energy production</td>
    </tr>
  </tbody>
</table>


# Plasmid identification
When searching for a simple web interface to perform the plasmid identification on the `Flye` assembly, I came across [this](https://www.reddit.com/r/bioinformatics/comments/179uyc5/finding_plasmids_in_rast/) post, mentioning PlasmidFinder as a simple web-based tool for plasmid discovery. This was ran with default parameters, using the `assembly.fasta` file from the [Flye assembly](#04_Flye). PlasmidFinder provided the following [report](https://cge.food.dtu.dk//cgi-bin/webface.fcgi?jobid=66473BB700006C2A8AAA16FC):

<table style="border-collapse: collapse; border: none;">
  <tr>
     <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/08c018cb-2958-42c6-a430-37e9737207f5">
     <br />
     Figure 9. Report detailing the matching plasmids from the `Flye` assembly.
  </tr>
</table>

# Antibiotic Resistance identification
Very similar to the previous step, antibiotic resistance was done via a web interface ([ResFinder](http://genepi.food.dtu.dk/resfinder). The species was set to the study species *E. faecium* and the remainder of the parameters were left as default, using the `assembly.fasta` file from the [Flye assembly](#04_Flye). ResFinder provided the following [report](http://genepi.food.dtu.dk/resfinder/job/gjugnxx0xe6nfyyiltzdzyyrfb9sfijg):

<table style="border-collapse: collapse; border: none;">
  <tr>
     <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/bd5c8742-a270-476f-8c33-4ff0e7ba1e48">
     <br />
     Figure 10. All matching antimicrobial agents expressed in the Flye assembly, along with their topological class, and the degree of resistance across the whole genome. A link is provided with the genetic background of the gene, showing specific genes/mutations associated with the particular resistance (if any).
  </tr>
</table>

<table style="border-collapse: collapse; border: none;">
  <tr>
     <td style="border: none;"><img src="https://github.com/sam-hur/1MB462-GenomeAnalysis/assets/83226062/8d241cbf-05ef-4b66-8c57-967c1b7ecb41">
     <br />
     Figure 11. An overview of the identity match to the specific resistance genes found, the identity of the sequence with the reference as well as information pertaining to its location (contig number), corresponding phenotypes, PubMed ID (PMID), and accession number of the gene. The Notes column is showing secondary information (e.g., describing its function).
  </tr>
</table>