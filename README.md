# coordinate-mapper
A pipeline to map SNP coordinates between two genome assemblies, a reference genome from which SNPs have been called and a query genome to map the SNP coordinates onto. If any positions are reported as unmapped, the pipeline automatically runs a BLAST search with flanking sequences and produces a final report of the unmapped positions. 

## Dependencies:
- MUMmer (>= version 4.0.0)
- CrossMap (https://github.com/soybase/crossmap-workflow)
- BLAST
- samtools

## Data Required:
1. Reference genome assembly, with .fai index in the same directory. Chromosomes are expected to be named in the format:<br> \<ANY PREFIX\>.Chr\<#\>
2. Query genome assembly, with .fai index in the same directory. Chromosomes are expected to be named in the format:<br> \<ANY PREFIX\>.Chr\<#\>
3. A 3-column tab-delimited BED file (chrom, pos, pos) with the SNP positions. Note that the BED file does not need to be 0-based, a 1-based position will output the mapped position as 1-based.

## Installation & Usage:
```
./coord-conversion.sh <reference.fa> <query.fa> <threads> <bed>
```

## Steps in the Pipeline:
1. Identify the names of the genome assemblies based on the .fai files
2. Extract all reference chromosomes into one FASTA file.
3. Extract each query chromosome into a FASTA file.
4. Run nucmer for each query chromosome against the reference chromosomes.
5. Run delta-filter on the resulting .delta files to filter and show-coords to convert to coords format.
6. Run the main CrossMap script to convert coordinates.
7. Recover inverted coordinates through the provided CrossMap script. 
9. Analyze results, if any positions are unmapped, extract 50 bp of flanking sequence on both sides of the SNP coordinate. All flanking sequence is extracted into a single FASTA file.<br> _(Note that in testing, no positions were recovered through the recover reverse coords script, and only an error message is printed if there are recovered coordinates to be considered.)_
10. Create a BLAST database of the query genome.
11. Run a blastn blasting the flanking sequences against the query database.
12. Analyze the BLAST results and produce a final report of the unmapped positions showing the top 5 BLAST hits or if there were no hits identified. 
