## GenomicsETL

Composable genomics in DuckDB, with R, the browser and agents as front ends.

<p align="center">
  <a href="https://github.com/RGenomicsETL/"><img src="logo.png" alt="RGenomicsETL" width="42%"/></a>
</p>

### DuckDB Extensions

Signed DuckDB 2.0 native and WebAssembly builds are published in [`RGenomicsETL/duckdb-extensions`](https://rgenomicsetl.github.io/duckdb-extensions/) (`stable` and `dev` channels), and release extensions ship in `duckdb/community-extensions`.

| Repository | Description | Distribution |
|---|---|---|
| [duckhts](https://github.com/RGenomicsETL/duckhts) | htslib 1.25 / bcftools 1.25 readers (BAM/CRAM, VCF/BCF, FASTA/FASTQ, BED, GFF, bigWig, tabix) with DuckDB VFS (`SET duckhts_file_system = 'duckdb'`) | `INSTALL duckhts FROM community;` · `Rduckhts` (CRAN) |
| [DuckVEP](https://github.com/RGenomicsETL/DuckVEP) | Ensembl VEP 116 consequence, HGVS, `ejc50` NMD, regulatory, SV/breakend, native LOFTEE, and phased haplotype annotation + `COPY ... (FORMAT csq)` BGZF VCF export | `INSTALL duckvep FROM community;` · `Rduckvep` · [HF models](https://huggingface.co/datasets/RgenomicsETL/duckvep-models) |
| [ducknng](https://github.com/RGenomicsETL/ducknng) | DuckDB binding to NNG scalability protocols, Arrow IPC RPC, and parallel HTTP fan-out | [duckdb-extensions](https://rgenomicsetl.github.io/duckdb-extensions/) |
| [ducksassy](https://github.com/RGenomicsETL/ducksassy) | Approximate string matching inside DuckDB via `sassy` | [duckdb-extensions](https://rgenomicsetl.github.io/duckdb-extensions/) |
| [duckminibwa](https://github.com/RGenomicsETL/duckminibwa) | Native genomic read alignment inside DuckDB | [duckdb-extensions](https://rgenomicsetl.github.io/duckdb-extensions/) |
| [DuckClinSemantics](https://github.com/RGenomicsETL/DuckClinSemantics) | Clinical variant semantics in DuckDB SQL | [duckdb-extensions](https://rgenomicsetl.github.io/duckdb-extensions/) |
| [DuckClinVarbitration](https://github.com/RGenomicsETL/DuckClinVarbitration) | Stream official ClinVar VCV XML releases into relational DuckDB evidence tables | [duckdb-extensions](https://rgenomicsetl.github.io/duckdb-extensions/) |

### R, Storage, Workflows & Agent Front Ends

| Repository | Description |
|---|---|
| [Rducks](https://github.com/RGenomicsETL/Rducks) | Register R scalar, table, and aggregate UDFs in DuckDB (in-process or distributed over NNG / `mirai`) |
| [VariantLake](https://github.com/RGenomicsETL/VariantLake) · [VariantStory](https://github.com/RGenomicsETL/VariantStory) | Incremental cohort variant store and rare-disease case reanalysis on DuckDB and DuckLake |
| [Rfmalloc](https://github.com/RGenomicsETL/Rfmalloc) · [Ropendal](https://github.com/RGenomicsETL/Ropendal) · [Rzarrs](https://github.com/RGenomicsETL/Rzarrs) | Out-of-core memory-mapped ALTREP arrays, OpenDAL filesystem access, and Zarr V3 for R |
| [Rminibwa](https://github.com/RGenomicsETL/Rminibwa) · [Rdragmap](https://github.com/RGenomicsETL/Rdragmap) · [RBCFTools](https://github.com/RGenomicsETL/RBCFTools) · [RGlimpse2](https://github.com/RGenomicsETL/RGlimpse2) | Native R bindings for read alignment, HTS utilities, and low-pass imputation |
| [tarshare](https://github.com/RGenomicsETL/tarshare) · [Rho](https://github.com/RGenomicsETL/Rho) | Durable `targets` results across hosts and an asynchronous agent runtime for R |

### Benchmarks, Demos & Packages

- **[duckseq](https://rgenomicsetl.github.io/duckseq/)**: Rebuilding genomics tools (`peakwhere`, `AIE`, `LDZip`, `DuckVEP`) in DuckDB SQL, checked against each original tool.
- **R-universe**: <https://rgenomicsetl.r-universe.dev>
- **Hugging Face models**: <https://huggingface.co/datasets/RgenomicsETL/duckvep-models>
