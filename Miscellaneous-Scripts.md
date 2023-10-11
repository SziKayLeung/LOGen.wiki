## Miscellaneous Scripts

**To use repo**  
`export PATH=$PATH:${path_to_LOGEN_directory}/miscellaneous`
#



### Subset fasta, gtf and bed files by transcript ID
 
**Pre-requisite**  
gtfparse (v1.2.1 - note higher version not compatible)

**Usage**  
subset gtf: `subset_fasta_gtf.py <input_gtf> --gtf -i <ID_txt> -o <output_name> -d <output_dir>`   
subset bed: `subset_fasta_gtf.py <input_bed> --bed -i <ID_txt> -o <output_name> -d <output_dir>`  
subset fasta: `subset_fasta_gtf.py <input_fasta> --fasta -i <ID_txt> -o <output_name> -d <output_dir>`   

ID_txt: a txt file with the list of transcriptID in the first column (no row names and no column names)  
Alternatively, list the transcripts to subset on command line, for example:     
`subset_fasta_gtf.py <input_gtf> --gtf -I <transcriptID1,transcriptID2> -o <output_name> -d <output_dir>`   

```
usage: subset_fasta_gtf.py [-h] [-i ID_LIST] [-I ID_LIST [ID_LIST ...]] [--fa]
                           [--gtf] [--bed] [-o OUTPUT] [-d DIR]
                           input

Subset fasta and gtf(gff) from list of ID

positional arguments:
  input                 Input file to subset: gtf(gff), fasta or bed

optional arguments:
  -h, --help            show this help message and exit
  -i ID_LIST, --id_list ID_LIST
                        Txt file of list of ID to subset, no rownames and
                        colnames
  -I ID_LIST [ID_LIST ...], --ID_list ID_LIST [ID_LIST ...]
                        list of ID to subset - direct on command line
                        delimited by ,
  --fa                  To subset fasta input file
  --gtf                 To subset gtf or gff input file
  --bed                 To subset bed input file
  -o OUTPUT, --output OUTPUT
                        Prefix for output file; Default: out.
  -d DIR, --dir DIR     Directory for output files. Default: directory of
                        input file.

```

**Example**  
```
$ head retained_ID.txt
PB.XX.YY
PB.XX.XY
$ subset_fasta_gtf.py test.gtf --gtf -i retained_ID.txt -o output
Reading in retained_IDs.txt
Reading gtf: test.gtf
Number of unique transcripts subsetted: 3541333
Writing: test_output.gtf
All Done
```

