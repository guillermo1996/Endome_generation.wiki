This is the documentation of the **ENDome generation** pipeline, a Snakemake workflow that builds both 3' and 5' end-tagged transcriptomes (**ENDomes**) from long-read RNAseq data. The pipeline also quantifies end-tagged single-cell or single-nucleus RNAseq data, and tests for differential usage of transcript ends between conditions and cell types.

Pipeline is in active development.

## What is an ENDome?

End-tagged single-cell libraries (e.g. 10x Genomics 3' or 5') only sequence a few hundred bases at one end of each transcript. This breaks an assumption of the tools that quantify transcripts by pseudoalignment, that a read can originate from any position along a transcript with the same probability. Tools such as [scUTRquant](https://github.com/Mayrlab/scUTRquant) solve this by quantifying the reads against a *truncated* transcriptome, in which every transcript is cut down to a fixed window at the sequenced end. Transcripts of the same gene whose truncated ends lie within a short distance of each other cannot be told apart by the reads, so they are merged into a single quantification unit, which we call a bin.

An **ENDome** is this truncated transcriptome, together with the information needed to interpret it: which full-length transcripts were collapsed into each bin, what their ORFs, proteins and UTRs look like, and how much biological information is lost by collapsing them. This pipeline differs from standard 3' UTRome approaches in three ways:

+ The transcriptome is assembled from **long-read data** of the tissue of interest, instead of taken from the reference annotation alone. Alternative transcript ends that are specific to that tissue are therefore part of the ENDome.
+ Transcripts can be truncated at their **5' end** as well as their 3' end, with [txendcutr](https://github.com/guillermo1996/txendcutr), a fork of [txcutr](https://github.com/mfansler/txcutr). This makes 5′ end-tagged libraries (e.g. 10x 5′) usable for transcript-end analyses.
+ Every bin receives a **Bin Information Content** score, which measures how interchangeable its member transcripts are at the ORF and protein level. A change in the usage of a bin whose members encode the same protein has a different meaning from a change in a bin that mixes biologically different transcripts.

## The pipeline

The pipeline is divided in two modules:

- **Module 1 - ENDome generation (steps 01 to 05)** builds the ENDomes from long-read RNAseq data.
- **Module 2 - UTR Quantification & Usage (steps 06 and 07)** quantifies the bins of each ENDome in single-cell or single-nucleus data, and tests for differential usage between conditions within each cell type.

![ENDome pipeline overview](figures/ENDome-Pipelines_v4.png)

| Step | What it does | Main tools |
|---|---|---|
| [01 Alignment](2.1-Alignment) | Aligns the long reads to the genome and sorts the alignments. PacBio reads are first processed into full-length reads. | minimap2, samtools; lima, isoseq, pbmm2 |
| [02 Transcriptome assembly](2.2-Transcriptome-assembly) | Assembles each sample, then merges all the samples of a group into one transcriptome. Optionally, validates it against [Isopedia](https://github.com/zhengxinchang/isopedia). | StringTie, isomatch, gffcompare, isoseq collapse, pigeon, Isopedia |
| [03 Artifact removal](2.3-Artifact-removal) | Classifies every transcript against the reference and removes likely artifacts. | pigeon |
| [04 ORF identification](2.4-ORF-identification) | Predicts the ORF, protein, UTRs and NMD sensitivity of each transcript, and selects the transcripts that enter the ENDome. | ORFannotate |
| [05 Truncation](2.5-Truncation) | Truncates the transcripts to a window at their 5′ or 3′ end, defines the bins, builds the ENDome database and scores the bins. | txendcutr, MMseqs2, DuckDB, kallisto |
| [06 UTR quantification](2.6-UTR-quantification) | Pseudoaligns the single-cell reads to each ENDome and generates bin-level count matrices. | scUTRquant (kallisto, bustools) |
| [07 UTR usage](2.7-UTR-usage) | Filters and pseudobulks the nuclei, and tests the differential usage of each bin between conditions within each cell type. | satuRn, stageR |

The ENDomes to build are listed in the configuration. A run can also start from a transcriptome or an ENDome built elsewhere, which skips the first steps. See [Configuration](1.3-Configuration#what-to-run-pipeline-runs).

## The Wiki

The wiki is organized in four parts, which follow the order in which the pipeline is normally used: how to run it, how it works, what it produces, and help.

**1. Running the pipeline**

- [1.1 Installation](1.1-Installation): requirements of the pipeline, how to install and the software environment of each tool.
- [1.2 Inputs](1.2-Inputs): files that the pipeline needs and their format, including external transcriptomes.
- [1.3 Configuration](1.3-Configuration): configuration files, how to select the ENDomes to build with `pipeline_runs`, the parameters that define an ENDome, the preset system used to set and compare the settings of each tool, and how the output folders are named after those settings.
- [1.4 Running the pipeline](1.4-Running-the-pipeline): commands to launch a run, targets and execution profiles.
- [1.5 Running on Verily Workbench](1.5-Running-on-Verily-Workbench): a walkthrough of a complete run on Verily Workbench with the single-cell data of the ASAP CRN Cloud.

**2. How it works**

- [2.1 Alignment](2.1-Alignment)
- [2.2 Transcriptome assembly](2.2-Transcriptome-assembly)
- [2.3 Artifact removal](2.3-Artifact-removal)
- [2.4 ORF identification](2.4-ORF-identification)
- [2.5 Truncation](2.5-Truncation)
- [2.6 UTR quantification](2.6-UTR-quantification)
- [2.7 UTR usage](2.7-UTR-usage)
- [2.8 Bin Information Content](2.8-Bin-Information-Content): definition of the score assigned to each bin, from the features that are compared to how they are combined, and how to interpret it.

**3. Outputs**

- [3.1 Output layout](3.1-Output-layout): where each step writes its results and how the files are named.
- [3.2 The ENDome database](3.2-ENDome-database): the tables and columns of the database generated for each ENDome.
- [3.3 Count matrices and differential usage](3.3-Count-matrices-and-differential-usage): count matrices of the single-cell dataset, and the tables of the differential usage analysis.
- [3.4 Reports](3.4-Reports): how to build and read the HTML reports of steps 02, 05 and 07.

**4. Help**

- [4.1 FAQ and troubleshooting](4.1-FAQ): answers to common questions and solutions to the most frequent errors.

## Background

The pipeline generalizes the approach used to build a brain-specific 3′ UTRome from Oxford Nanopore long-read data in Fairbrother-Browne *et al.* (bioRxiv 2025, https://doi.org/10.1101/2025.03.04.641379), where it was used to detect differential 3′ UTR usage in genes such as *APP* and *SNCA*. Both the truncation strategy and the quantification are based on the work of Mervin M. Fansler: [txcutr](https://github.com/mfansler/txcutr) and [scUTRquant](https://github.com/Mayrlab/scUTRquant) (Fansler *et al.*, Nature Communications 2024, https://doi.org/10.1038/s41467-024-48254-9).

## Getting help

Please open an [issue](https://github.com/guillermo1996/Endome_generation/issues) in the repository, or contact Guillermo Rocamora Pérez (guillermorocamora@gmail.com).