    # rawdata here:
    (base) [diana.baetscher@akc0ss-vu-134 20240918_NFSfecal_MiFish]$ pwd
    /genetics/edna/rawdata/20240918_NFSfecal_MiFish

    # working directory here:
    (base) [diana.baetscher@akc0ss-vu-134 bogo_fecal]$ pwd
    /genetics/edna/workdir/northernfurseals/bogo_fecal

    # set DATA= to the directory with the rawdata files
    DATA=/genetics/edna/rawdata/20240918_NFSfecal_MiFish

    # below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
    NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
    echo "${NAMELIST}"

    # this provides the "basename" for the files, each of which has a read 1 and read 2

    # activate the cutadapt environment
    (base) [diana.baetscher@akc0ss-vu-134 bogo_fecal]$ source activate cutadaptenv

    # make a trimmed directory to put those files

    # Iterate over all elements in the above array
    for i in ${NAMELIST}; do
       cutadapt --error-rate 0.2 --discard-untrimmed -g GCCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed/${i}_R1.fastq.gz -p 
    trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
    done > cutadapt.out


    # then switching over to DADA2 in the Rstudio project attached to the Bogoslof dataset.

    And then I'll use the output from DADA2 for the blastn search:

    # run blastn on Sedna using blastn_sedna.sh script for slurm

    # taxonkit
    cat NFSfecal_mifish_blastn_out | taxonkit lineage -c -i 14 > NFSfecal_mifish_taxlineage.txt

    taxonkit reformat NFSfecal_mifish_taxlineage.txt -i 16 > NFSfecal_mifish_shorttaxlineage.txt
