This page describes how to install the pipeline, and what is downloaded the first time it runs.

## Requirements

| Requirement | Details |
|---|---|
| [pixi](https://pixi.sh) | Provides Snakemake (`>=9.23.0,<10`) and conda (`>=26.5.3,<27`). |
| Internet access | Needed during installation and during the first run. See [What is downloaded](#what-is-downloaded). |
| Disk space | About 6 GB for the software environments. The data needs far more, see [Running the pipeline](Running-the-pipeline#resources). |
| Memory and cores | The heaviest rules need around 60 GB of RAM. The default profile uses up to 64 cores, which can be lowered. See [Running the pipeline](Running-the-pipeline#resources). |

The pipeline has been developed and tested with human data (GRCh38 and GENCODE). Other species have not been tested, see the [FAQ](FAQ#can-i-use-a-species-other-than-human).

## Installation steps

1. Install pixi, if it is not already installed:

    ```bash
    curl -fsSL https://pixi.sh/install.sh | sh
    ```

    The installer places pixi in `~/.pixi/bin` and adds it to the `PATH` of new interactive shells. In a non-interactive shell call it with its full path: `~/.pixi/bin/pixi`.

2. Clone the repository and install the Snakemake environment:

    ```bash
    git clone https://github.com/guillermo1996/Endome_generation.git
    cd Endome_generation
    pixi install
    ```

    `pixi install` reads [`pixi.toml`](https://github.com/guillermo1996/Endome_generation/blob/main/pixi.toml) and [`pixi.lock`](https://github.com/guillermo1996/Endome_generation/blob/main/pixi.lock), and creates the environment in `.pixi/` inside the repository.

3. Check the installation and start the pixi shell:

    ```bash
    pixi shell
    snakemake --version
    ```

4. (Optional) Create all the tool environments before the first run:

    ```bash
    snakemake --conda-create-envs-only
    ```

    This step is useful to separate the installation problems from the analysis problems. The configuration must be valid for this command to work, so prepare the [inputs](Inputs) first.

All the commands of this documentation are executed from the root of the repository after `pixi shell` to load the snakemake enviroment.

## Software environments

Each tool runs in its own conda environment, defined in [`workflow/envs/`](https://github.com/guillermo1996/Endome_generation/tree/main/workflow/envs). Snakemake creates them under `.snakemake/conda/` the first time they are needed, and reuses them in later runs. An environment is rebuilt only when its definition file changes.

| Tool | Version | Step | Environment |
|---|---|---|---|
| [minimap2](https://github.com/lh3/minimap2) | 2.28 | 01 | `minimap2.yaml` |
| [samtools](https://www.htslib.org) | 1.21 | 01 | `samtools.yaml` |
| [StringTie](https://github.com/gpertea/stringtie) | 3.0.0 | 02 | `stringtie.yaml` |
| [isomatch](https://github.com/zhengxinchang/isomatch) | v0.6.0 | 02 | Release binary, downloaded into `tools/` |
| [gffcompare](https://github.com/gpertea/gffcompare) | 0.12.6 | 02 | `gffcompare.yaml` |
| [pigeon](https://isoseq.how/classification/pigeon.html) (pbpigeon) | 1.4.0 | 03 | `pigeon.yaml` |
| [ORFannotate](https://github.com/egustavsson/ORFannotate) | v1.0.0 | 04 | Environment file of the ORFannotate release |
| R / Bioconductor | 4.5.3 / 3.22 | 02, 04, 05, 06, 07 | `r.yaml` and `r.post-deploy.sh` |
| [txendcutr](https://github.com/guillermo1996/txendcutr) | GitHub | 05 | Installed by `r.post-deploy.sh` |
| [MMseqs2](https://github.com/soedinglab/MMseqs2) | 18.8cc5c | 05 | `mmseqs2.yaml` |
| [DuckDB](https://duckdb.org) (R package) | 1.5.4.2 | 05 | `r.yaml` |
| kallisto / bustools (scUTRquant build) | 0.46.2sq / 0.40.0 | 05, 06 | `scutrquant-kallisto-bustools.yaml` |
| [scUTRquant](https://github.com/Mayrlab/scUTRquant) | v0.5.1 | 06 | Release, downloaded into `tools/`. It manages its own environments. |
| [satuRn](https://github.com/statOmics/satuRn) | 1.18.0 | 07 | `r.yaml` |
| dreamlet, DRIMSeq, stageR, DEXSeq | 1.8.0, 1.38.0, 1.32.0, 1.56.0 | 07 | `r.yaml` |

The versions of ORFannotate, isomatch and scUTRquant are set in the configuration (`orfannotate_settings`, `isomatch_version` and `scUTRquant_settings`), so they can be changed without editing the rules. See [Configuration](Configuration).

## What is downloaded

Three tools are not installed through conda. Their releases are downloaded from GitHub into the `tools/` folder of the repository the first time a rule needs them, and they are reused in later runs:

| Tool | Version (config key) | Folder | Used in |
|---|---|---|---|---|
| [isomatch](https://github.com/zhengxinchang/isomatch) | `v0.6.0` (`isomatch_version`) | `tools/isomatch-<version>/` | Step 02, only with the isomatch merge presets (`iso*`). |
| isomatch TSS/TES evidence files | Same as isomatch | `tools/isomatch-<version>-guides/` | Step 02, only with the merge presets that set `use_bed_files: True`. |
| [ORFannotate](https://github.com/egustavsson/ORFannotate) | `v1.0.0` (`orfannotate_settings: version`) | `tools/ORFannotate-<version>/` | Step 04. |
| [scUTRquant](https://github.com/Mayrlab/scUTRquant) | `v0.5.1` (`scUTRquant_settings: version`) | `tools/scUTRquant-<version>/` | Step 06. |

## Updating

```bash
git pull
pixi install
```

If the update changes an environment file, Snakemake rebuilds that environment in the next run. If it changes the default settings of a tool, the outputs of that step and of the following ones are written to new folders, and the previous results are kept. See [Output folder hashing](Configuration#output-folder-hashing).

## Next step

Prepare the reference files and the sample sheets: [Inputs](Inputs).
