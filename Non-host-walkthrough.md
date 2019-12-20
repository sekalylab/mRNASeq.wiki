**non-host mapping**

step 1: download kraken2 and install
```bash
wget https://github.com/DerrickWood/kraken2/archive/v2.0.8-beta.tar.gz
tar -xzvf v2.0.8-beta.tar.gz
cd kraken2-2.0.8-beta
bash install_kraken2.sh /mnt/rstor/SOM_PATH_RXS745U/bin/kraken2_2.0.8
cd ..
rm -r kraken2-2.0.8-beta
rm v2.0.8-beta.tar.gz
```

step 2: build nt db for kraken2
```bash
/mnt/rstor/SOM_PATH_RXS745U/bin/kraken2_2.0.8/kraken2-build \
  --download-library nt \
  -db /mnt/rstor/SOM_PATH_RXS745U/genome/kraken
```
Low complexity sequences will be masked using `dustmasker` (from NCBI-blast), insure it is in your bin. 