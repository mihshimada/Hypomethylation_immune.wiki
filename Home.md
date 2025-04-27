# Count Flanking CpG Sites and Sequence Context

## CpGContextCounter.py
This script analyzes CpG sites on the DNA methylation array (EPIC, Illumina) and counts the number of additional CpG sites within ±35 bp of the target CpG site. It also extracts the bases immediately flanking the target CpG and classifies them as W (A or T) or S (C or G) based on their identity.

The flanking CpG sites are categorized as follows:
- 0: No additional CpG sites within the flanking region
- 1: One additional CpG site
- 2: Two additional CpG sites
- 3: Three or more additional CpG sites

This analysis is performed using the `EPIC_annotation_HeadLines50` sample file (first 50 lines). As long as the first column contains the ID and the second column contains the forward sequence, the analysis can be conducted.

The results are output to `EPIC_context.txt`.

---

# Calculate the Total Length of Detected DMPs (in Mb)

## region_length_summary.py
This script calculates the total genomic length of partially methylated domains (PMDs) using position information output by methpipe during PMD prediction.

Requirements:
- Each methpipe result file must be in `.txt` format.
- Files must contain at least three tab-separated columns: `chr`, `start`, `end`.
- Replace `directory_path` with the path to the directory containing the files to be analyzed.
- Only methpipe output files should be placed in the directory.

---

# Calculate the Overlapping Regions Between PMDs

## pairwise_overlap_length.py
This script compares the overlapping regions between multiple genomic region files (e.g., PMDs predicted by methpipe), calculates overlapping lengths in megabases (Mb), and outputs the results.

Requirements:
- Tab-delimited text files with at least three columns: `chr`, `start`, `end`.
- Only relevant files should be placed in the directory.

---

# Align and Merge Multiple bedGraph Files into Unified Genomic Intervals

## merge_bedgraph.sh
This program merges multiple bedGraph files into a unified matrix.  
In this study, bedGraph files were generated from standardized Repli-seq bigWig files using the `bigWigToBedGraph` tool from UCSC.

Project structure:
- project-root/
  - scripts/
    - generate_merged_ranges.py    (Step 1: Generate merged genomic ranges)
    - map_values_to_ranges.py      (Step 2: Map values to merged ranges)
  - merge_bedgraph.sh              (Main pipeline script)
  - list.txt                       (List of input bedGraph files, one per line)

---

# Probe-wise Region Annotation Based on Chromosomal Coordinates

## annotate_probes.sh
This program annotates each DNA methylation probe on the EPIC array with region-specific information (e.g., early/late replication timing).

Project structure:
- project-root/
  - CpGRegionAnnotator.py          (Annotate EPIC probes with regional information)
  - annotate_probes.sh             (Main pipeline script)
  - list.txt                       (Text file listing input bedGraph files)
  - EPIC_context.txt               (Input file with probe-level information\*)
  - EPIC_annotation.txt            (Annotation file linking probe IDs to genomic regions\*\*)

\* The `EPIC_context.txt` should have the ProbeID in the first column.  
\*\* Chromosome information should be in the third column, position (hg19) in the fourth.

---

# Merge Datasets Downloaded from the ENCODE Project

## mergeBEDbyTarget.py
This script merges overlapping genomic peak regions by target (e.g., CTCF, H3K27ac) from BED files of blood samples.

Requirements:
- Standard 3-column BED format: `chr`, `start`, `end`.
- A mapping file `files_assay_target.txt` with two columns:
  - First: BED file prefix (e.g., `ENCFF001ABC`)
  - Second: Assay target name (e.g., `CTCF`)

Project structure:
- project-root/
  - mergeBEDbyTarget.py           (Merges overlapping BED regions)
  - files_assay_target.txt        (Mapping file)
  - A.bed, B.bed, ...             (Input BED files)

---

# Feature Region Overlap Checker

## GenomicFeatureLocator.py
This script checks whether genomic features (e.g., CpG sites, SNPs) overlap with annotated regions (e.g., ENCODE).

Requirements:
- `files.txt`: List of ENCODE annotation files (one per line).
- ENCODE region files: Tab-separated without header (`chr`, `start`, `end`).
- `feature_file.txt`: List of features like:
  - chr1_123456
  - chr5_234567
  - ...

Project structure:
- project-root/
  - GenomicFeatureLocator.py      (Identify overlap)
  - feature_file.txt              (List of features)
  - files.txt                     (List of annotation files)
  - POLR2A_merged.txt             (Example annotation file)

Output:
- `count_result.txt`: Summary of overlap counts.
- `*_inside_features.txt`: List of overlapped feature IDs per annotation file.
