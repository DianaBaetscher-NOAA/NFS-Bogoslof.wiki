Just trying to get a quick peek at the Northern Fur Seal data...


Standard workflow using cutadapt and dada2 on the eDNA VM:

following the bioinformatics basics here: 

https://github.com/DianaBaetscher-NOAA/SEAK-MiFish/wiki/Initial-bioinformatics-on-the-eDNA-VM

But that used the older version of the MiFish F primer... try again with the new primer sequence.

```
# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20240418_furseals_eDNA

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --error-rate 0.2 --discard-untrimmed -g GCCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed_errorRate/${i}_R1.fastq.gz -p trimmed_errorRate/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done > cutadapt_errorRate.out
```
increasing the error rate in the primer sequence to capture both versions of MiFish, potentially.