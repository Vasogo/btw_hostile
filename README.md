# btw_hostile — Host Read Removal Pipeline

Human read removal using [hostile](https://github.com/bede/hostile) via Docker.

## Overview

`hostile clean` aligns reads against a human reference index and removes any that map, producing dehosted FASTQ files safe for downstream metagenomic analysis.

## Prerequisites

| Requirement | Version on this VM |
|---|---|
| Docker | 29.3.1 |
| hostile image | `colinbrislawn/hostile:2.0.2` |
| Reference index | `/home/ubuntu/disk_dbs/hostile/` (human-t2t-hla, Bowtie2) |

The Bowtie2 index files live at `/home/ubuntu/disk_dbs/hostile/`:

```
human-t2t-hla.1.bt2
human-t2t-hla.2.bt2
human-t2t-hla.3.bt2
human-t2t-hla.4.bt2
human-t2t-hla.rev.1.bt2
human-t2t-hla.rev.2.bt2
```

## Quick start

### Paired-end reads

```bash
docker run --rm \
  -v /home/ubuntu/disk_dbs:/home/ubuntu/disk_dbs \
  -v $(pwd):/data \
  -w /data \
  colinbrislawn/hostile:2.0.2 \
  bash -c "
    export HOSTILE_CACHE_DIR=/home/ubuntu/disk_dbs/hostile
    hostile clean \
      --fastq1 sample_R1.fastq.gz \
      --fastq2 sample_R2.fastq.gz \
      --aligner bowtie2 \
      --aligner-args ' --seed 1992 ' \
      --output dehosted/ \
      --airplane \
      --threads 4
  "
```

### Single-end reads

```bash
docker run --rm \
  -v /home/ubuntu/disk_dbs:/home/ubuntu/disk_dbs \
  -v $(pwd):/data \
  -w /data \
  colinbrislawn/hostile:2.0.2 \
  bash -c "
    export HOSTILE_CACHE_DIR=/home/ubuntu/disk_dbs/hostile
    hostile clean \
      --fastq1 sample.fastq.gz \
      --aligner bowtie2 \
      --aligner-args ' --seed 1992 ' \
      --output dehosted/ \
      --airplane \
      --threads 4
  "
```

## Downloading test data

### Public data (no credentials required)

Use `colinbrislawn/sra-tools-bash:3.2.3` to fetch any public SRA run. The example below uses two child gut metagenomics samples that were confirmed to work end-to-end:

```bash
mkdir -p test_data test_output

# Step 1 — prefetch SRA files
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "prefetch SRR36835535 SRR36835274"

# Step 2 — convert to paired FASTQ
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "
    fasterq-dump --threads 4 --split-3 --mem 4G SRR36835535/SRR36835535.sra &&
    fasterq-dump --threads 4 --split-3 --mem 4G SRR36835274/SRR36835274.sra &&
    pigz *.fastq
  "
```

Then run hostile with `--fastq1 test_data/SRR36835535_1.fastq.gz --fastq2 test_data/SRR36835535_2.fastq.gz` etc.

### dbGaP-controlled data (e.g. TEDDY / phs001442)

Controlled-access runs like `SRR7558518` require a dbGaP authorization key:

1. Log in to [dbGaP](https://dbgap.ncbi.nlm.nih.gov/) and request access to `phs001442`
2. Download your project `.ngc` key file from "My Requests → keys"
3. Pass it to prefetch:

```bash
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v /path/to/your.ngc:/ngc/key.ngc \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "prefetch --ngc /ngc/key.ngc SRR7558518 SRR7558519"
```

> **Note:** The EC2 instance IAM role alone is not sufficient — dbGaP authorization is user-scoped and requires the `.ngc` key.

## Key flags explained

| Flag | Value | Why |
|---|---|---|
| `HOSTILE_CACHE_DIR` | `/home/ubuntu/disk_dbs/hostile` | Tells hostile where the pre-downloaded index lives |
| `--aligner bowtie2` | — | Short-read aligner; use `minimap2` for long reads |
| `--aligner-args ' --seed 1992 '` | — | Reproducible alignment (fixed random seed) |
| `--airplane` | — | Offline mode — skip index download check |
| `--threads` | 4 | Match to available CPUs |
| `--output` | `dehosted/` | Output directory; `-` streams to stdout |

## Output

`hostile clean` writes cleaned FASTQ files named `<original>.clean.fastq.gz` (paired: `.clean.1.fastq.gz` / `.clean.2.fastq.gz`) to the `--output` directory, plus a JSON log with read counts.

## Nextflow integration

This step runs as the `HOSTILE` process in `nf-reads-profiler` (see `modules/house_keeping.nf`). The pipeline mounts `/home/ubuntu/disk_dbs` via `docker.runOptions` in `nextflow.config` and sets `params.hostile_db = '/home/ubuntu/disk_dbs/hostile'`.

## Available indexes

The `human-t2t-hla` index (bundled here) covers the T2T-CHM13v2.0 human genome plus HLA decoys. Additional remote indexes — including viral, bacterial, and mouse references — can be listed with:

```bash
docker run --rm \
  -v /home/ubuntu/disk_dbs/hostile:/root/.local/share/hostile \
  colinbrislawn/hostile:2.0.2 \
  bash -c "python3 -c \"import hostile.lib as l; print(l.list_indexes())\""
```
