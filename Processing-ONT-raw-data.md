# Processing ONT raw data

To set-up scripts:  
`export PATH=$PATH:<path_to_LOGen>/assist_ont_processing`

#
#### Collapse ONT reads

To run one sample (`<sample_fasta>`) using E.Tseng's [`collapse_isoforms_by_sam.py`](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step):

```
# align with minimap2 and sort
# <genome_fasta> = reference fasta
minimap2 -ax splice -t 30 -uf --secondary=no -C5 ${genome_fasta} ${sample_fasta} > ${samplename}.fastq.sam 
sort -k 3,3 -k 4,4n ${samplename}.fastq.sam > ${samplename}.fastq.sorted.sam

# run cupcake collapse
python collapse_isoforms_by_sam.py --input ${sample_fasta} -s ${samplename}.fastq.sorted.sam --dun-merge-5-shorter -c 0.85 -i 0.95 -o ${samplename} 

# generate file documenting ID from original raw reads to obtain abundance
generate_ont_clustered_cupcake.py --cluster ${id_file} --o ${samplename}_cluster_id.csv

# run cupcake abundance 
get_abundance_post_collapse.py ${samplename} ${samplename}_cluster_id.csv

# generating file for downstream demultiplex
demux_ont_samples.py --dir ${dir_to_reads} --o ${path_to_output}/${samplename}_sample_id.csv

# run cupcake demultiplex
demux_isoseq_with_genome.py --mapped_fafq ${sample_fasta} \
    --read_stat ${samplename}.read_stat.txt \
    --classify_csv ${path_to_output}/${samplename}_sample_id.csv \
    -o ${samplename}_fl_count.txt
```

To run one sample using Iso-Seq3 collapse using [Iso-Seq3 collapse](https://isoseq.how/classification/isoseq-collapse.html)
```
pbmm2 align --preset ISOSEQ --sort ${genome_fasta} ${sample_fasta} ${samplename}_mapped.bam --log-level TRACE --log-file collapsed.log
isoseq3 collapse ${samplename}_mapped.bam ${samplename}_collapse.gff --do-not-collapse-extra-5exons
```