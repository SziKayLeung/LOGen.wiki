
**To use repo**  
`export PATH=$PATH:${path_to_LOGEN_directory}/miscellaneous`
#

### Subset SQANTI classification file based on genes and reads
```
Subset sqanti classification file by target genes

optional arguments:
  -h, --help            show this help message and exit
  --target_gene TARGET_GENE
                        Txt file of list of target genes for filtering; column
                        1: ENSEMBL ID; column 2: genename
  --class_file CLASS_FILE
                        SQANTI input classification file
```
#

### Colour bed file by abundance and coding potential 

**Pre-requisite**  

**Command**  

```
colour_transcripts_by_countandpotential.py \
 --abundance=<path>/demux.csv \
 --bed=<path>/test.bed12 \
 --cpat=<path>/test.ORF_prob.best.tsv \
 --noORF=<path>/test.no_ORF.txt \
 --species=<human/mouse> \
 --dir=<path_output> \
 --output=output 
```

**Detailed usage**  
```
usage: colour_transcripts_by_countandpotential.py [-h] [--bed BED]
                                                  [--cpat CPAT]
                                                  [--noORF NOORF] [--a A]
                                                  [--o O] [-s {human,mouse}]
                                                  [-d DIR]

Colour Transcripts from ONT and Iso-Seq Targeted Transcriptome by abundance
and coding potential

optional arguments:
  -h, --help            show this help message and exit
  --bed BED, --input_bed BED
                        Sorted bed12 file from the final merged dataset
  --cpat CPAT, --cpat_ORF CPAT
                        CPAT output file of best ORFs
  --noORF NOORF, --CPAT_noORF NOORF
                        CPAT output file of transcripts with no ORFs
  --a A, --abundance A  Abundance file of FL reads from final merged dataset
  --o O, --output O     Output coloured bed12 file from the final merged
                        dataset. Default: output
  -s {human,mouse}, --species {human,mouse}
                        Directory for output files. Default: Directory of
                        input bed.
  -d DIR, --dir DIR     Directory for output files. Default: Directory of
                        input bed.
```

**Mandatory inputs**
* Abundance file (two different formats can be used as input):   
   a. Merged full-length reads per isoform across all samples: generates one bed file (`<output>_coloured.bed12`)  
   b. Full-length reads per isoform across samples that are unique or common to phenotype/genotype: generates three bed files<br> `<output>_concat_counts_coloured.bed12`: transcripts detected in both datasets, note the shading is based on the sum of reads across both datasets<br>
`<output>_unique_<dataset1>_counts_coloured.bed12`: transcripts unique to dataset 1<br>
`<output>_unique_<dataset2>_counts_coloured.bed12`: transcripts unique to dataset 2 
    * Abundance file must have a `dataset` column (i.e. case, control, Both; case = FL reads only in case samples, control = FL reads only in control samples, Both = FL reads detected in both case and control samples)
    * Abundance file must have `<dataset1>_sum_FL` and `<dataset2>_sum_FL`, which tabulates the total number of FL reads across samples associated with different datasets (i.e. case_sum_FL = total FL reads in case samples, control_sum_FL = total FL reads in control samples). 
    * Note the `<dataset1>` and `<dataset2>` in the `<dataset1>_case_FL` and `<dataset2>_case_FL` columns and in the `dataset` column must be identical. For example, if dealing with an AD dataset, there would be two columns: `AD_sum_FL` and `Control_sum_FL`, and in the `dataset` column, the values would either be `AD`, `Control`, `Both`.
 
```
# abundance file for format a
$ head demux_merged.csv
isoform,MergedFL
PB.1.1,60
PB.1.2,20
Pb.1.3,50

# abundance file for format b
$ head demux_merged_genotype.csv
isoform,S1FL,S2FL,S3FL,case_sum_FL,control_sum_FL,dataset
PB.1.1,10,40,0,50,0,case
PB.1.2,0,0,20,0,20,control
PB.1.3,20,20,10,40,10,Both

# phenotype file 
sample, phenotype
S1,case
S2,case
S3,control
```

* Bed file of the dataset

**Optional inputs**
* Coding potential: if input is not available, isoforms will be shaded in black by abundance
   * --cpat
   * --noORF 
   * --species <human/mouse> to determine threshold (default) for coding potential
* Output directory: default directory is current directory with existing bed file

**Output colour codes**<br>
<br>
![image](https://github.com/SziKayLeung/LOGen/assets/33493350/cf02e994-4e8a-42f6-b07f-d18b66bb7c02)

#
### Create a fasta file based on best ORF defined from CPAT

```
usage: extract_fasta_bestorf.py [-h] [--fa FA] [--orf ORF] [--o_name O_NAME]
                                [--o_dir O_DIR]

Extracting the fasta sequence for the best ORF predicted from CPAT

optional arguments:
  -h, --help            show this help message and exit
  --fa FA, --input_fasta FA
                        Fasta sequence generated from CPAT.
  --orf ORF, --best_orf ORF
                        File generated from CPAT tabulating the best ORF only
  --o_name O_NAME, --output_name O_NAME
                        Output name.
  --o_dir O_DIR, --output_dir O_DIR
                        Output path and name for list of ONT retained
                        transcript IDs

```


#
### Visualize transcripts using ggtranscript

