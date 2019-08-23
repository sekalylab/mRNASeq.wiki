**non-host mapping**

step 1: build blast db
```bash
export BLASTDB=/mnt/projects/SOM_PATH_RXS745U/genome/blast_refseq-rna  
cd $BLASTDB  
perl ~/bin/ncbi-blast-2.2.31+/update_blastdb.pl refseq-rna  
perl update_blastdb.pl taxdb
ls *.tar.gz | xargs -n1 tar -xzvf  
rm *.tar.gz
rm *.tar.gz.md5
```  
