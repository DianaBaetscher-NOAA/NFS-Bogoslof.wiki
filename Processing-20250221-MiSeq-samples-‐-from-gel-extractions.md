Initial data processing locally.

    DATA=/Users/diana.baetscher/git-repos/NFS-Bogoslof/MiSeq_data/20250221_NFSwater_MiFish


    for i in ${NAMELIST}; do
       cutadapt --discard-untrimmed -g GCCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
    done > cutadapt.out


Ran dada2 locally in R and then using those outputs to blast NCBI on Sedna.