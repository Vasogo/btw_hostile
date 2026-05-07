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

### FMT cohort — Crohn's disease (PRJNA1262688)

52 paired-end WGS metagenomics samples from CD recipients (pre/post-FMT) and donors, submitted by the Chinese University of Hong Kong. All public, no credentials required.

```bash
mkdir -p test_data test_output

# Step 1 — prefetch SRA files
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "prefetch SRR33557485 SRR33557486"

# Step 2 — convert to paired FASTQ
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "
    fasterq-dump --threads 4 --split-3 --mem 4G SRR33557485/SRR33557485.sra &&
    fasterq-dump --threads 4 --split-3 --mem 4G SRR33557486/SRR33557486.sra &&
    pigz *.fastq
  "
```

| SRR | Sample | Type |
|---|---|---|
| SRR33557485 | B014 | pre-FMT recipient |
| SRR33557486 | B013 | pre-FMT recipient |

Then run hostile with `--fastq1 test_data/SRR33557485_1.fastq.gz --fastq2 test_data/SRR33557485_2.fastq.gz` etc.

### FMT cohort — *C. difficile* infection (PRJNA1263159)

42 paired-end WGS metagenomics samples from CDI recipients (pre/post-FMT) and donors, also from the Chinese University of Hong Kong. All public, no credentials required.

```bash
mkdir -p test_data test_output

# Step 1 — prefetch SRA files
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "prefetch SRR33578122 SRR33578123"

# Step 2 — convert to paired FASTQ
docker run --rm \
  -v ~/.ncbi:/root/.ncbi \
  -v $(pwd)/test_data:/data \
  -w /data \
  colinbrislawn/sra-tools-bash:3.2.3 \
  bash -c "
    fasterq-dump --threads 4 --split-3 --mem 4G SRR33578122/SRR33578122.sra &&
    fasterq-dump --threads 4 --split-3 --mem 4G SRR33578123/SRR33578123.sra &&
    pigz *.fastq
  "
```

| SRR | Sample | Type |
|---|---|---|
| SRR33578122 | FR0019_1 | pre-FMT recipient |
| SRR33578123 | FR0018_3 | pre-FMT recipient |

Then run hostile with `--fastq1 test_data/SRR33578122_1.fastq.gz --fastq2 test_data/SRR33578122_2.fastq.gz` etc.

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

## Processing the FMT cohort samples

Run all four FMT cohort samples through hostile in a loop. Each sample is first subsampled to 1 M read pairs with fastp for consistent counts, using the same thread count for both steps.

```bash
mkdir -p test_output

declare -A THREADS=(
  [SRR33557485]=4   # CD cohort
  [SRR33557486]=8   # CD cohort
  [SRR33578122]=4   # CDI cohort
  [SRR33578123]=8   # CDI cohort
)

for SAMPLE in SRR33557485 SRR33557486 SRR33578122 SRR33578123; do
  T=${THREADS[$SAMPLE]}
  echo "==> $SAMPLE ($T threads)"

  # Step 1: subsample to 1 M read pairs
  docker run --rm \
    -v $(pwd):/data \
    -w /data \
    getwilds/fastp:1.1.0 \
    fastp \
      --in1 test_data/${SAMPLE}_1.fastq.gz \
      --in2 test_data/${SAMPLE}_2.fastq.gz \
      --out1 test_output/${SAMPLE}_sub_1.fastq.gz \
      --out2 test_output/${SAMPLE}_sub_2.fastq.gz \
      --reads_to_process 1000000 \
      --disable_adapter_trimming \
      --disable_quality_filtering \
      --disable_length_filtering \
      --json test_output/${SAMPLE}_fastp.json \
      --html /dev/null \
      --thread $T

  # Step 2: remove host reads
  docker run --rm \
    -v /home/ubuntu/disk_dbs:/home/ubuntu/disk_dbs \
    -v $(pwd):/data \
    -w /data \
    colinbrislawn/hostile:2.0.2 \
    bash -c "
      export HOSTILE_CACHE_DIR=/home/ubuntu/disk_dbs/hostile
      hostile clean \
        --fastq1 test_output/${SAMPLE}_sub_1.fastq.gz \
        --fastq2 test_output/${SAMPLE}_sub_2.fastq.gz \
        --aligner bowtie2 \
        --aligner-args ' --seed 1992 ' \
        --output test_output/ \
        --force \
        --airplane \
        --threads $T
    " > test_output/${SAMPLE}.json
done
```

### Results

| Sample | Cohort | Reads in | Reads removed | Reads out |
|---|---|---|---|---|
| SRR33557485 (B014) | CD / PRJNA1262688 | 2,000,000 | 12 | 1,999,988 |
| SRR33557486 (B013) | CD / PRJNA1262688 | 2,000,000 | 0 | 2,000,000 |
| SRR33578122 (FR0019_1) | CDI / PRJNA1263159 | 2,000,000 | 20 | 1,999,980 |
| SRR33578123 (FR0018_3) | CDI / PRJNA1263159 | 2,000,000 | 1,100 | 1,998,900 |

Three of four samples are overwhelmingly microbial. SRR33578123 is a notable outlier — 1,100 human read pairs removed per million, roughly 100× more than the others.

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
