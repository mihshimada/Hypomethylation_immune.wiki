# Count Flanking CpG Sites and Sequence Context
``
CpGContextCounter.py
``

This script analyzes CpG sites on the DNA methylation array (EPIC, Illumina) and counts the number of additional CpG sites within ±35 bp of the target CpG site. It also extracts the bases immediately flanking the target CpG and classifies them as W (A or T) or S (C or G) based on their identity.

The flanking CpG sites are categorized as follows:

•	0 if there are no additional CpG sites within the flanking region,

•	1 if there is one additional CpG site,

•	2 if there are two additional CpG sites,

•	3 if there are three or more additional CpG sites.

This analysis is performed using the EPIC_annotation_HeadLines50 sample file (first 50 lines). As long as the first column contains the ID and the second column contains the forward sequence, the analysis can be conducted. The results are output to EPIC_context.txt.


# Calculate the total length of detected DMPs (in Mb)
``
region_length_summary.py
``

This script calculates the total genomic length of partially methylated domains (PMDs) using position information output by methpipe during PMD prediction.
Each methpipe result file must be in .txt format and contain at least three tab-separated columns: chr, start, and end.
Please replace directory_path with the path to the directory containing the files to be analyzed.
The script processes all .txt files in the specified directory as methpipe output files.
Please do not place unrelated .txt files in the same directory, as they will also be included in the calculation.


# Calculate the overlapping regions between PMDs.
``
pairwise_overlap_length.py
``

This script compares, in pairs, the overlapping regions between multiple genomic region files (e.g., PMDs predicted by methpipe), calculates their overlapping lengths in megabases (Mb), and outputs the results.
Prepare tab-delimited text files in the target directory that contain at least three columns: chr, start, and end. Please do not place any unrelated text files in that directory.


# Align and merge multiple bedGraph files into unified genomic intervals
``
merge_bedgraph.sh
``

This program merges multiple bedGraph files into a single unified matrix. In our study, bedGraph files were generated from standardized Repli-seq bigWig files—separated by replication timing—using the bigWigToBedGraph tool, a component of the UCSC Genome Browser command-line utilities. These files were then integrated using this program.

```markdown
project-root/
├── scripts/
│   ├── generate_merged_ranges.py     # Step 1: Generate merged genomic ranges
│   └── map_values_to_ranges.py       # Step 2: Map values to merged ranges
├── merge_bedgraph.sh                 # Main pipeline script
├── list.txt                          # List of input bedGraph files (one per line)
```



# Probe-wise Region Annotation Based on Chromosomal Coordinates
``
annotate_probes.sh
``

This program annotates each DNA methylation probe on EPIC array with region-specific information (e.g., early/late replication timing) based on chromosomal coordinate overlap.

```markdown
project-root/
├── CpGRegionAnnotator.py          # Annotate EPIC probes with regional information
├── annotate_probes.sh             # Main pipeline script
├── list.txt                       # Text file listing input bedGraph files (one per line)
├── EPIC_context.txt               # Input file containing probe-level information*
├── EPIC_annotation.txt            # Annotation file linking probe IDs to genomic** 
```

*The EPIC_context.txt is intended to be the output file from CpGContextCounter.py, but it is designed to work as long as the ProbeID column is the first column.

**In practice, the program will work as long as the ProbeID is in the first column, the chromosome information is in the third column, and the position information (here based on hg19) is in the fourth column.


# Merge datasets downloaded from the ENCODE project based on specified criteria.
``
mergeBEDbyTarget.py
``

This script processes BED files corresponding to a specific assay target (e.g., CTCF, H3K27ac) in blood samples. It merges overlapping genomic peak regions per chromosome and reports the number of overlapping peaks (i.e., how many input BED files support each merged region).


- Reads a mapping file that links BED file IDs to assay targets.

- Groups BED files by target.

- Merges overlapping peaks across files per target and chromosome.

- Outputs merged regions along with the count of overlapping peaks.



## Requirements
- BED files in standard 3-column format: `chr`, `start`, `end`.

- A mapping file named `files_assay_target.txt` with two tab-separated columns:
  - First column: BED file prefix (e.g., `ENCFF001ABC`)
  - Second column: assay target name (e.g., `CTCF`)

```markdown
project-root/
├── mergeBEDbyTarget.py         # Merges overlapping BED regions per target; reports regions that appeared at least once
├── files_assay_target.txt      # Tab-delimited file mapping BED file IDs to assay targets (e.g., H3K27ac)
├── A.bed                       # Example BED file (input)
├── B.bed                       # Example BED file (input)
├── ...                          # Additional BED files for other assay targets
```

# Feature Region Overlap Checker
``
GenomicFeatureLocator.py
``

This Python script checks whether genomic features (e.g., CpG sites and SNPs) overlap with annotated regions (e.g., ENCODE regions) across autosomes (chr1–chr22). It outputs a summary of counts and IDs of overlapping features per file.

## Requirements
- files.txt: A text file listing the ENCODE annotation files to be compared.
Each line should contain one filename (e.g., POLR2A_merged.txt).

- ENCODE Region Files (Assuming the output file from mergeBEDbyTarget.py):  
    Format: Tab-separated files with the following columns (no header):  
    Chromosome   start   end  
    Chromosome must be integers (e.g., 1–22)  
    Sorted automatically in the script. 


- feature_file.txt: A feature list file (e.g., CpG sites and SNPs)  
    Format:  
    chr1_123456  
    chr5_234567  
    ...


```markdown
project-root/
├── GenomicFeatureLocator.py    # Identify whether features fall inside/outside regions
├── feature_file.txt              # Mapping between BED file names and assay targets
├── files.txt                      # List of merged BED file names to be processed
├── POLR2A_merged.txt         # Example input merged BED file
├── …                          # Additional mergedBED files for other assay targets
```


## Output

- count_result.txt  
    A tab-separated summary file:  
```markdown
    feature        inside       outside  
    ENCODE1        123           456  
    ENCODE2        78            921  
```

- *_inside_features.txt   
    For each annotation file, a list of feature IDs that overlapped with any region


# Summarize CpG information from cis-eQTMs on a per-gene basis
eQTMgeneRanker.py

This program takes the cis-eQTM information reported by Keshawarz et al.* and, for each gene, (i) counts how many CpG sites are linked to that gene through an eQTM relationship, and (ii) assigns each of those CpG sites a rank indicating how strong its association is relative to the other CpGs for the same gene.

*A. Keshawarz et al., Expression quantitative trait methylation analysis elucidates gene regulatory effects of DNA methylation: the Framingham Heart Study. Sci Rep 13, 12952 (2023).


## Input file format
The script expects a tab-delimited text file (e.g. ALL_cis.tsv) where each row represents one CpG–gene cis-eQTM pair.
Columns are assumed to appear in the following order:
1.	rs_ID
CpG probe ID (e.g. Illumina CpG ID such as cg01768446).
2.	ProbesetID
Ensembl gene ID (optionally with version), i.e. the gene whose expression is associated with the CpG (e.g. ENSG00000187741.15).
3.	RSq
Coefficient of determination (R²) for the eQTM model.
4.	Fx
Regression coefficient (effect size) of the CpG on gene expression.
Positive values indicate a positive association; negative values indicate a negative association.
5.	T
Test statistic (t-value) for the association.
6.	log10P
Base-10 logarithm of the P value for the association (typically negative; more negative = stronger evidence).
7.	ENSG_base
Ensembl gene ID without version (e.g. ENSG00000187741).
8.	cis_trans
Indicates whether the association is cis or trans (this script uses rows labeled cis).
9.	distance_to_TSS
Genomic distance (in bp) from the CpG site to the transcription start site (TSS) of the gene.
10.	cg_chr
Chromosome of the CpG site (e.g. 16).
11.	cg_pos
Genomic position of the CpG site.
12.	gene_chr
Chromosome of the gene/TSS (e.g. chr16).
13.	TSS_pos
Genomic position of the transcription start site of the gene.

```markdown
    cg01768446	ENSG00000187741.15	0.028775734	-4.863105529	-7.867244717	-14.23524043	ENSG00000187741	cis	99354	16	89916011	chr16	89816657
```


# Summarize eQTM information on a per-probe basis
eQTMprobeAggregator.py

eQTMprobeAggregator reorganizes the gene-level eQTM summary into a probe (CpG)-centric view.
It reads the output file produced by the gene-level script (e.g. eQTM_Framingham_cis_1row_gene_rank_NP.txt) and, for each CpG ID, lists all genes with which the CpG forms a cis-eQTM, together with:

the gene label (e.g. ENSG00000123456_P or _N)

the rank of that CpG among all eQTMs for that gene

the number of CpGs in that sign group for the gene

the total number of CpGs linked to that gene


This makes it easy to answer:
“For this CpG, which genes does it regulate, and how strongly is it ranked for each gene?”

## Input
•	File: eQTM_Framingham_cis_1row_gene_rank_NP.txt

•	Format: tab-delimited, one line per “gene × sign (P/N)” entry
Required columns (4):
1. GeneID

e.g. ENSG00000123456_P (positive Fx) or ENSG00000123456_N (negative Fx)

2. CpGs(joined)

colon-separated list of CpGs for that gene/sign.

Each CpG is encoded as
```markdown
cg_id*chr*pos*rank
```
3. #CpGs(sign)

number of CpGs in this sign group (P or N) for that gene

4. #CpGs(total)

total number of CpGs linked to the gene (P + N)
