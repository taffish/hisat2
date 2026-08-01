taf-hisat2 2.2.3-r1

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

Help and version:
  taf-hisat2 -- --version
  taf-hisat2 -- --help
  taf-hisat2 hisat2 --version
  taf-hisat2 hisat2 --help
  taf-hisat2 hisat2-build --help
  taf-hisat2 hisat2-inspect --help

Examples:
  taf-hisat2 hisat2-build genome.fa genome
  taf-hisat2 hisat2 -x genome -U reads.fq.gz -S output.sam
  taf-hisat2 hisat2 -x genome -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S output.sam
  taf-hisat2 hisat2 -f -x genome -U reads.fa -S output.sam --no-spliced-alignment
  taf-hisat2 -x genome -U reads.fq.gz -S output.sam
  taf-hisat2 hisat2-inspect -n genome
  taf-hisat2 hisat2_extract_splice_sites.py genes.gtf > splicesites.txt
  taf-hisat2 hisat2_extract_exons.py genes.gtf > exons.txt
  taf-hisat2 hisat2-build --ss splicesites.txt --exon exons.txt genome.fa genome

Included commands:
  hisat2, hisat2-build, hisat2-inspect, small/large index binaries,
  hisat2-repeat, splice/exon/SNP helper scripts, read statistics, simulation
  helpers, python, python3, perl, gzip, bzip2, samtools, and curl.

Common options:
  -x <idx>                 HISAT2 index basename
  -U <reads>               Single-end reads
  -1 <m1> -2 <m2>          Paired-end reads
  -S <sam>                 SAM output file
  -p, --threads <int>      Thread count
  --rna-strandness <spec>  RNA-seq strandness
  --dta                    Report alignments for transcript assemblers
  --no-spliced-alignment   Disable spliced alignment
  --known-splicesite-infile <file>
  --novel-splicesite-outfile <file>

Notes:
  The clearest command-mode form is taf-hisat2 hisat2 ...
  If the first argument is a HISAT2 option, TAFFISH forwards it to hisat2.
  Prebuilt genome indexes are not bundled; build with hisat2-build or mount
  your own index directory. SRA support, HISAT-3N, and HISAT-genotype are not
  included. Use dedicated TAFFISH apps for larger SAM/BAM/VCF workflows.
  HISAT2 2.2.3 provides upstream-native ARM support through bundled SSE2NEON.
  Reference-building scripts under /opt/hisat2/scripts may download large data.
  Legacy recipes that call bowtie2-build require the separate taf-bowtie2 app.

Container:
  image: ghcr.io/taffish/hisat2:2.2.3-r1
  platforms: linux/amd64, linux/arm64

Upstream:
  homepage: https://daehwankimlab.github.io/hisat2/
  source:   https://github.com/DaehwanKimLab/hisat2
  release:  v2.2.3
  license:  GPL-3.0-or-later; bundled SSE2NEON under MIT
  citation: PMID 25751142; PMID 31375807

Detailed documentation:
  https://github.com/taffish/hisat2
