The pipeline needs a reference genome and annotation, the long-read samples that the ENDomes are built from, and the single-cell dataset in which the ENDomes are quantified. This page describes each input and its format. The configuration keys that point to them are set in [`config/config.yaml`](https://github.com/guillermo1996/Endome_generation/blob/main/config/config.yaml), see [Configuration](Configuration).

| Input | Config key | Used in |
|---|---|---|
| Reference genome (FASTA) | `ref_genome` | Steps 01 to 05 |
| Reference annotation (GTF) | `ref_annotation` | Steps 02 to 04 |
| Long-read sample sheet (TSV) | `input_endome_samples` | Steps 01 and 02 |
| Single-cell sample sheet (CSV) | `sc_dataset: sample_sheet` | Step 06 |
| scUTRquant configuration template (YAML) | `sc_dataset: scUTRquant_config_template` | Step 06 |
| Cell annotation table (TSV) | `sc_dataset: cell_annotations` | Step 07 |
| Sample table (TSV) | `sc_dataset: sample_table` | Step 07 |

## Reference genome and annotation

| Key | Expected file |
|---|---|
| `ref_genome` | GRCh38 primary assembly. A `.fai` index is created next to it if it is missing, so the folder must be writable the first time. |
| `ref_annotation` | GENCODE annotation. The pipeline is developed with GENCODE v48. |

The annotation must have the `gene_type` and `transcript_type` attributes, which the ORF filters use to select protein-coding genes and transcripts. Both files can be downloaded from GENCODE:

```bash
mkdir -p resources && cd resources
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_48/GRCh38.primary_assembly.genome.fa.gz
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_48/gencode.v48.annotation.gtf.gz
gunzip GRCh38.primary_assembly.genome.fa.gz gencode.v48.annotation.gtf.gz
```

## Long-read samples

The long reads can come from Oxford Nanopore or PacBio. Basecalling and read pre-processing are done outside the pipeline, so the starting point is one FASTQ file per sample, or one aligned BAM file per sample.

The samples are listed in a tab-separated file, set with `input_endome_samples` (default `data/endome_input_samples.tsv`), with one row per sample and the following columns:

| Column | Description |
|---|---|
| `dataset` | Dataset name, as used in `input_dataset`. |
| `group` | Sample group within the dataset: `control` or `case`. |
| `sample_id` | Sample name. It must be unique within the dataset, and it is used in the file names of steps 01 and 02. |
| `file_type` | `fastq`: raw reads, the sample starts at step 01. `bam`: aligned reads, the sample skips the alignment and starts at step 02. |
| `path` | Path to the FASTQ (`.fastq` or `.fastq.gz`) or BAM file. |

Example:

```text
dataset	group	sample_id	file_type	path
Ebbert	control	sample_A	fastq	/data/Ebbert_2023/sample_A.fastq.gz
Ebbert	control	sample_B	fastq	/data/Ebbert_2023/sample_B.fastq.gz
Ebbert	case	sample_C	fastq	/data/Ebbert_2023/sample_C.fastq.gz
Wood	control	sample_D	bam	/data/Wood/sample_D_sorted.bam
```
### Datasets and groups

All the samples of the selected dataset and group are assembled together into a single transcriptome. The group is selected with the configuration `input_group`:

| `input_group` | Samples that are assembled together |
|---|---|
| `control` | The samples with `group = control`. |
| `case` | The samples with `group = case`. |
| `control_case` | Both groups pooled. |

The labels `control` and `case` are fixed, but they do not need to mean healthy and diseased.

> **Note:** the values of `dataset`, `group` and `sample_id` become part of the output folder and file names, so they must follow these rules:
>
> - They can contain letters, numbers and symbols such as `-` and `_` (e.g. `Ebbert_2023`, `control-batch1`, `sample_1131-A`).
> - They **cannot contain a dot (`.`)**, since the pipeline uses the dot to separate the fields of the file names.
> - They cannot contain a slash (`/`) or spaces, since they are used to build paths.

### BAM inputs

A sample with `file_type: bam` is used as it is by StringTie. The BAM file must be sorted by coordinate and aligned to the same genome as `ref_genome`, with a spliced long-read aligner.

### PacBio data

The default alignment preset is meant for Nanopore cDNA reads (`-ax splice`). For PacBio HiFi reads, add a preset with the flags recommended by minimap2 (e.g. `-ax splice:hq -uf`) and select it with `minimap2_preset`, see [Configuration](Configuration#tool-settings-the-preset-system). A dedicated PacBio entry point based on the IsoSeq workflow is in development.

## Single-cell dataset

Module 2 quantifies every ENDome in one single-cell or single-nucleus dataset, described in the `sc_dataset` block of the configuration:

```yaml
sc_dataset:
  # Step 06: scUTRquant sample sheet and config template
  sample_sheet: "data/my_dataset/sample_sheet.csv"
  scUTRquant_config_template: "config/scUTRquant_config.yaml"

  # Step 07: cell annotation and sample tables
  cell_annotations: "data/my_dataset/cell_annotations.tsv.gz"
  sample_table: "data/my_dataset/sample_table.tsv"
  exclude_samples: []

  # Step 07: what to compare
  stratify_by: "region"
  celltypes: null
  contrasts: ["Condition1-Control", "Condition2-Control", "Condition1-Condition2"]
  covariates: ["sex", "rin", "age"]
```

### Single-cell sample sheet

Step 06 runs [scUTRquant](https://github.com/Mayrlab/scUTRquant) once per ENDome, so the sample sheet is a regular [scUTRquant sample file](https://github.com/Mayrlab/scUTRquant#sample-file).

| Column | Description |
|---|---|
| `sample_id` | Unique library name. It becomes the prefix of the cell identifiers (`<sample_id>_<barcode>`). |
| `file_type` | `fastq`, or `bam` for Cell Ranger BAM files. |
| `files` | The files of the library, separated by semicolons, as R1;R2 pairs, one pair per lane: `lane1_R1.fastq.gz;lane1_R2.fastq.gz;lane2_R1.fastq.gz;lane2_R2.fastq.gz`. |

The [scUTRquant examples](https://github.com/Mayrlab/scUTRquant#running-examples) show complete sample sheets and configurations.

### scUTRquant configuration template

The template ([`config/scUTRquant_config.yaml`](https://github.com/guillermo1996/Endome_generation/blob/main/config/scUTRquant_config.yaml)) is a regular [scUTRquant configuration file](https://github.com/Mayrlab/scUTRquant#configuration-file). The pipeline copies it once per ENDome and fills in `target`, `targets_config` and `sample_file`, so these can be left empty. The other keys are passed to scUTRquant unchanged. 

| Key | Description |
|---|---|
| `dataset_name` | Name of the dataset, used in the output file names (`<dataset_name>.txs.Rds`). |
| `tech`, `strand` | Read structure and orientation, passed to `kallisto bus`. |
| `bx_whitelist` | Barcode whitelist of the chemistry. |
| `min_umis` | Minimum number of UMIs for a barcode to be kept as a cell. |

Settings by chemistry, from the scUTRquant examples:

| Library | `tech` | `strand` | Barcode whitelist | ENDome end |
|---|---|---|---|---|
| 10x 3′ v2  *(untested)* | `10xv2` | `--fr-stranded` | `737K-august-2016.txt` | `3p` |
| 10x 3′ v3 / v3.1 | `10xv3` | `--fr-stranded` | `3M-february-2018.txt` | `3p` |
| 10x 5′ v1.1 / v2 *(untested)* | `10xv2` | `--rf-stranded` | `737K-august-2016.txt` | `5p` |

The whitelists can be downloaded with `tools/scUTRquant-<version>/extdata/bxs/download_10X_whitelists.sh`.

<!-- TODO(GR): the 10x 5' row has not been run through the pipeline yet. Confirm tech/strand/whitelist with the first 5' dataset (Team Lee). -->

### Cell annotations and sample table (step 07)

Step 07 needs two tables that describe the nuclei and the samples of the dataset. They depend on how each dataset was annotated, so they are prepared outside the pipeline.

**Cell annotation table** (`cell_annotations`), with one row per nucleus:

| Column | Description |
|---|---|
| `library_id` | Library of the nucleus. It must match a `sample_id` of the single-cell sample sheet. |
| `barcode` | Cell barcode as written by scUTRquant (e.g. `AAACCCAAGCAGCAGT`, without the `-1` suffix of Cell Ranger). Together with `library_id`, it builds the nucleus identifier `<library_id>_<barcode>`. |
| `sample_id` | Biological sample of the nucleus. A sample can have several libraries, and their nuclei are pooled in the pseudobulk. |
| `celltype` | Cell type of the nucleus. Nuclei with an empty cell type are removed. |

Nuclei that are missing from the table are removed. Any other column is kept as a nucleus annotation.

```text
library_id	barcode	sample_id	celltype
sample1_ACG_S20	AAACCCAAGCAGCAGT	sample1_ACG	Astrocytes
sample1_ACG_S20	AAACCCACAAGTTGGG	sample1_ACG	Oligodendrocytes
```

**Sample table** (`sample_table`), with one row per sample:

| Column | Description |
|---|---|
| `sample_id` | Sample, as in the cell annotation table. |
| `group` | Condition of the sample, the values compared by `contrasts` (e.g. `PD`, `PDD`, `Control`). |
| *stratification column* | The column named by `stratify_by` (e.g. `region`). |
| *covariates* | One column per entry of `covariates`. They cannot have missing values. |

Samples whose group is not in any contrast are ignored.

```text
sample_id	group	region	sex	rin
sample1_ACG	PDD	ACG	M	3.9
sample1_IPL	PDD	IPL	M	3.2
```

The remaining keys define the tests:

| Key | Description |
|---|---|
| `exclude_samples` | `sample_id` values removed before the analysis (e.g. outliers). |
| `stratify_by` | Column of the sample table. One model is fitted per value (e.g. per brain region) and cell type. `null` fits all the samples together. |
| `celltypes` | Cell types tested. `null` tests every cell type in the pseudobulk. |
| `contrasts` | Comparisons between values of `group`, written as `<group1>-<group2>`. Every contrast is tested from the same fit, so group names cannot contain a `-`. |
| `covariates` | Columns of the sample table added to the model. Numeric covariates are centred and scaled, and the rest are treated as factors. A covariate that is constant within a fit is dropped from it. |

The thresholds of the test (minimum nuclei per sample, minimum samples per group, expression filters, p-value type) are tool settings, set in `satuRn_settings`, see [Configuration](Configuration#tool-settings-the-preset-system).

## Next step

Choose what to run and with which settings: [Configuration](Configuration).
