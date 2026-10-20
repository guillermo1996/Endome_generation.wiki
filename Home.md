This is the documentation of the **ENDome generation** pipeline, a Snakemake workflow that builds both 3' and 5' end-tagged transcriptomes (**ENDomes**) from long-read RNAseq data. Pipeline also quantifies end-tagged single-cell or single-nucleus RNAseq data, and test for differential usage of transcript ends between conditions and cell types.

> **Status:** the pipeline is in active development. Steps 01 to 06 are functional, while step 07 (differential testing with `satuRn`) is implemented, but not part of the default workflow yet.

## What is an ENDome?

End-tagges single-cell libraries (e.g. 10x Genomics 3' or 5') only sequence a few hundred bases at one end of each transcript. This breaks an assumption of the tools that quantify transcripts by pseudoalignment, that a read can originate from any position along a transcript with the same probability. Tools such as [scUTRquant](https://github.com/Mayrlab/scUTRquant) solve this by quantifying the reads against a *truncated* transcriptome, in which every transcript is cut down to a fixed window at the sequenced end. Transcripts of the same gene whose ends lie close together are left with nearly identical windows, and the reads cannot tell them apart. They are merged into a single quantification unit, which we call a **bin**.

And **ENDome** is this truncated transcriptome, together with the information needed to interpret it: which full-length transcripts were collapsed into each bin, what their ORFs, proteins and UTRs look like, and how much biological information is lost by collapsing them. This pipeline differs from the original 3' UTRome approach in three ways:

+ The transcriptome is assembled from **long-read data** of the tissue of interest, instead of taken from the reference annotation alone. Alternative transcript ends that are specific to that tissue are therefore part of the ENDome.
+ Transcripts can be truncated at their **5' end** as well as their 3' end, with [txendcutr](https://github.com/guillermo1996/txendcutr), a fork of txcutr. This makes 5′ end-tagged libraries (e.g. 10x 5′) usable for transcript-end analyses.
+ Every bin recevies a **Bin Information Content** score, which measures how interchangeable its member transcripts are at the ORF and protein level. A change in the usage of a bin whose members encode the same protein has a different meaning from a change in a bin that mixes biologically different transcripts.

## The pipeline

The pipeline is divided in two modules:

- **Module 1 - ENDome generation (steps 01 to 05)** builds the ENDomes from long-read RNAseq data.
- **Module 2 - UTR Quantification & Usage (steps 06 and 07)** quantifies the bins of each ENDome in single-cell or single-nucleus data, and tests for differential usage between conditions within each cell type.

![ENDome pipeline overview](figures/ENDome-Pipelines_v4.png)

| Step | What it does | Main tools |
|---|---|---|
| 01 Alignment | Aligns the long reads to the genome and sorts the alignments. | minimap2, samtools |
| 02 Transcriptome assembly | Assembles each sample, then merges all the samples of a group into one transcriptome. | StringTie, isomatch, gffcompare |
| 03 Artifact removal | Classifies every transcript against the reference and removes likely artifacts. | pigeon |
| 04 ORF identification | Predicts the ORF, protein, UTRs and NMD sensitivity of each transcript, and selects the transcripts that enter the ENDome. | ORFannotate |
| 05 Truncation | Truncates the transcripts to a window at their 5′ or 3′ end, defines the bins, builds the ENDome database and scores the bins. | txendcutr, MMseqs2, DuckDB, kallisto |
| 06 UTR quantification | Pseudoaligns the single-cell reads to each ENDome and generates bin-level count matrices. | scUTRquant (kallisto, bustools) |
| 07 UTR usage *(in development)* | Filters and pseudobulks the nuclei, and tests the differential usage of each bin between conditions within each cell type. | satuRn, stageR |

Each step is described in [Pipeline steps](Pipeline-steps).

## The Wiki

The wiki is organized in three parts, which follow the order in which the pipeline is normally used: how to run it, how it works, and what it produces.

**Running the pipeline**

- [Installation](01-Execution/01-Installation): requirements of the pipeline, how to install it, the software environment of each tool, and what is downloaded the first time it runs.
- [Inputs](Inputs): files that the pipeline needs and their format.
- [Configuration](02-Configuration): configuration files, parameters that define an ENDome, the preset system used to set and compare the settings of each tool, and how the output folders are named after those settings.
- [Running the pipeline](03-Running-the-pipeline): commands to launch a run, execution profiles, the time, memory and disk that each step needs, and how to start from an intermediate step, such as an existing transcriptome.
- [Running on Verily Workbench](04-Running-on-Verily-Workbench): a walkthrough of a complete run on Verily Workbench with the single-cell data of the ASAP CRN Cloud.

**How it works**

- [Pipeline steps](Pipeline-steps): aim of each of the seven steps, rules and tools involved.
- [Bin Information Content](Bin-Information-Content): definition of the score assigned to each bin, from the features that are compared to how they are combined, and how to interpret it.

**Outputs**

- [Output layout](Output-layout): where each step writes its results, how the files are named, which ones are the most relevant, and the format of the main tables.
- [The ENDome database](ENDome-database): the tables and columns of the database generated for each ENDome.
- [Reports and differential usage](Reports-and-differential-usage): how to read the ENDome report, the count matrices of the single-cell dataset, and the tables and reports of the differential usage analysis.

**Help**

- [FAQ and troubleshooting](FAQ): answers to common questions and solutions to the most frequent errors.

## Background

The pipeline generalizes the approach used to build a brain-specific 3′ UTRome from Oxford Nanopore long-read data in Fairbrother-Browne *et al.* (bioRxiv 2025, https://doi.org/10.1101/2025.03.04.641379), where it was used to detect differential 3′ UTR usage in genes such as *APP* and *SNCA*. Both the truncation strategy and the quantification are based on the work of Mervin M. Fansler: [txcutr](https://github.com/mfansler/txcutr) and [scUTRquant](https://github.com/Mayrlab/scUTRquant) (Fansler *et al.*, Nature Communications 2024, https://doi.org/10.1038/s41467-024-48254-9).

## Getting help

Please open an [issue](https://github.com/guillermo1996/Endome_generation/issues) in the repository, or contact Guillermo Rocamora Pérez (guillermorocamora@gmail.com).