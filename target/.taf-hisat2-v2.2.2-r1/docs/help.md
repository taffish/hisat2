taf-hisat2 2.2.2-r1

TAFFISH wrapper for HISAT2, a fast and sensitive aligner for DNA and RNA
sequencing reads.

Usage:
  taf-hisat2 [TAF-APP-OPTION]
  taf-hisat2 [HISAT2-CMD] [HISAT2-ARGS...]
  taf-hisat2 [HISAT2-OPTION] [HISAT2-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream option calls:
  taf-hisat2 -- --version
  taf-hisat2 -- --help
  taf-hisat2 -x genome -U reads.fq.gz -S output.sam

Upstream commands:
  taf-hisat2 hisat2 --version
  taf-hisat2 hisat2 --help
  taf-hisat2 hisat2-build --help
  taf-hisat2 hisat2-inspect --help

Recommended examples:
  taf-hisat2 hisat2-build genome.fa genome
  taf-hisat2 hisat2 -x genome -U reads.fq.gz -S output.sam
  taf-hisat2 hisat2 -x genome -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S output.sam
  taf-hisat2 hisat2 -f -x genome -U reads.fa -S output.sam --no-spliced-alignment
  taf-hisat2 hisat2-inspect -n genome
  taf-hisat2 hisat2-inspect -s genome
  taf-hisat2 hisat2_extract_splice_sites.py genes.gtf > splicesites.txt
  taf-hisat2 hisat2_extract_exons.py genes.gtf > exons.txt
  taf-hisat2 hisat2-build --ss splicesites.txt --exon exons.txt genome.fa genome

Included commands:
  hisat2                              Main alignment wrapper
  hisat2-build                        Index builder wrapper
  hisat2-inspect                      Index inspector wrapper
  hisat2-align-s, hisat2-align-l       Small/large index aligner binaries
  hisat2-build-s, hisat2-build-l       Small/large index builder binaries
  hisat2-inspect-s, hisat2-inspect-l   Small/large index inspector binaries
  hisat2-repeat                       Repeat helper binary
  hisat2_extract_splice_sites.py       Extract splice sites from GTF
  hisat2_extract_exons.py              Extract exons from GTF
  hisat2_extract_snps_haplotypes_UCSC.py
  hisat2_extract_snps_haplotypes_VCF.py
  hisat2_simulate_reads.py
  hisat2_read_statistics.py

Common HISAT2 options:
  -x <idx>                 HISAT2 index basename
  -U <reads>               Single-end reads, comma-separated if multiple
  -1 <m1> -2 <m2>          Paired-end read files
  -S <sam>                 SAM output file
  -p, --threads <int>      Number of alignment threads
  -f                       Input reads are FASTA
  -q                       Input reads are FASTQ
  --rna-strandness <spec>  RNA-seq strandness
  --dta                    Report alignments for transcript assemblers
  --dta-cufflinks          Report alignments for Cufflinks
  --no-spliced-alignment   Disable spliced alignment, useful for DNA mapping
  --summary-file <file>    Write alignment summary to a file
  --new-summary            Use the newer summary format
  --known-splicesite-infile <file>
  --novel-splicesite-outfile <file>
  --un, --al               Write unaligned or aligned unpaired reads
  --un-gz, --al-gz         Write gzip-compressed unpaired read outputs
  --un-bz2, --al-bz2       Write bzip2-compressed unpaired read outputs

Common hisat2-build options:
  --ss <file>              Splice-site file
  --exon <file>            Exon file
  --snp <file>             SNP file
  --haplotype <file>       Haplotype file
  --large-index            Force a large index
  -p, --threads <int>      Number of build threads

Notes:
  - This command runs HISAT2 inside the TAFFISH container image.
  - The clearest command-mode form is taf-hisat2 hisat2 ...
  - taf-hisat2 --help and taf-hisat2 --version are handled by the TAFFISH
    command wrapper. Use taf-hisat2 hisat2 --version or taf-hisat2 -- --version
    for the upstream HISAT2 version.
  - If the first argument is a HISAT2 option, taf-hisat2 forwards it to hisat2,
    so taf-hisat2 -x genome -U reads.fq.gz -S output.sam also works.
  - gzip and bzip2 are included because the upstream wrapper uses them for
    compressed read inputs and selected compressed output options.
  - Both python and python3 are included because upstream wrappers still use
    /usr/bin/env python while newer helper scripts use python3.
  - Perl and samtools are included for upstream wrappers and helper scripts.
    For larger downstream SAM/BAM workflows, prefer taf-samtools and
    taf-bcftools as separate TAFFISH apps.
  - Prebuilt genome indexes are not bundled. Build indexes with hisat2-build or
    provide your own mounted/shared HISAT2 index directory.
  - SRA access is not enabled in this build because upstream USE_SRA requires
    the NCBI NGS/VDB toolkit. Convert SRA accessions to FASTQ before running
    this app.
  - HISAT-3N commands are not included in upstream v2.2.2. They live on a
    separate upstream branch and should be packaged separately if needed.
  - HISAT-genotype is a separate upstream project and is not included here.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.

Container:
  image: ghcr.io/taffish/hisat2:2.2.2-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: HISAT2
  homepage: https://daehwankimlab.github.io/hisat2/
  source:   https://github.com/DaehwanKimLab/hisat2
  release:  https://github.com/DaehwanKimLab/hisat2/releases/tag/v2.2.2
  license: GPL-3.0-or-later
  citation: Kim et al. 2015; Kim et al. 2019
  doi: 10.1038/nmeth.3317; 10.1038/s41587-019-0201-4
