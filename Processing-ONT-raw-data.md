To set-up python3 scripts in this repository:  
`export PATH=$PATH:<path_to_LOGen>/assist_ont_processing`

## Pipeline

Detailed below are steps to process raw ONT data from multiple samples and datasets. 

1. Basecall each flow cell (using *Guppy*) and filter ONT raw reads (Q>7)
2. Demultiplex basecalled reads in each run using [*Porechop*](https://github.com/rrwick/Porechop) if multiplexing (barcodes) was performed 
3. Align ONT raw reads from each sample to the reference genome using *Minimap2*
4. Correct ONT aligned reads from each sample using [*TranscriptClean*](https://github.com/mortazavilab/TranscriptClean) (Note: this step may be redundant if using super accuracy basecaller)
5. Concatenate corrected fasta files (output from *TranscriptClean*) from all the samples to generate one merged fasta file (`merged.fasta`)
6. Run [`adapt_cupcake_to_ont.py`](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/adapt_cupcake_to_ont.py) to generate `sample_id.csv`, which documents the origin of ONT corrected reads prior to merging (used later to generate abundance file)
7. Re-align ONT corrected reads (`merged.fasta`) to reference genome using [*pbmm2*](https://github.com/PacificBiosciences/pbmm2)
7. Collapse ONT `merged.fasta` using [*Iso-Seq3 collapse*](https://isoseq.how/classification/isoseq-collapse.html), which outputs: `<prefix>.fasta`, `<prefix>.gff`, `<prefix>.group_stat.txt`, `<prefix>.read_stat.txt`, `<prefix>.abundance.txt`
8. Run [`demux_cupcake_collapse.py`](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/demux_cupcake_collapse.py) with `sample_id.csv` and `<prefix>.group_stat.txt` to generate an abundance file (expression matrix) at a sample-level
9. Annotate and filter ONT dataset (now merged, aligned and collapsed) with *SQANTI3* using `<prefix>.gff` as input

Note: `adapt_cupcake_to_ont.py` and `demux_cupcake_collapse.py` were written to adapt Iso-Seq3/cupcake collapse to ONT (rather than Iso-Seq) data.

#
#### After read correction using *TranscriptClean*

Shown below are example commands to process ONT data after correction with *TranscriptClean*.

```
# concatenate ONT corrected fasta to one dataset
tclean_fa=$(ls ${<path_to_transcript_clean_dir>)/*.fa) 
cat ${tclean_fa} > merged.fa

# generate supplementary sample file (merged_sample_id.csv) as input downstream 
adapt_cupcake_to_ont.py <path_to_transcript_clean_dir> -o merged 

# align merged ONT corrected  
pbmm2 align --preset ISOSEQ --sort ${genome.fasta} merged.fasta merged_mapped.bam --log-level TRACE --log-file merged.log

# isoseq3 collapse
isoseq3 collapse merged_mapped.bam merged_collapse.gff --do-not-collapse-extra-5exons

# generate abundance file 
demux_cupcake_collapse.py merged_collapse.read_stat.txt merged_sample_id.csv 

# annotate and filter
sqanti3_qc.py merged_collapse.gff ${genome.gtf} ${genome.fasta}

```