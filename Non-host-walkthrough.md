**non-host mapping**

step 1: build blast db
```bash
export binDir=/mnt/projects/SOM_PATH_RXS745U/bin
export BLASTDB=/mnt/projects/SOM_PATH_RXS745U/genome/blast_refseq-rna  
cd $BLASTDB  
perl $binDir/ncbi-blast-2.2.31+/update_blastdb.pl refseq-rna  
perl update_blastdb.pl taxdb
ls *.tar.gz | xargs -n1 tar -xzvf  
rm *.tar.gz
rm *.tar.gz.md5
```  
  
step 2: extract species of all entries
```bash
export binDir=/mnt/projects/SOM_PATH_RXS745U/bin
$binDir/ncbi-blast-2.2.31+/bin/blastdbcmd \
    -db refseq-rna \
    -entry all \  
    -outfmt "%g,%T,%L,%C" >> $genomeDir/blast_refseq-rna/refseq-rna.species.csv
```