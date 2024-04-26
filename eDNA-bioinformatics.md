Jamie generated MiFish amplicon sequencing data for all Bogoslof water samples. These were sequenced using one 2x150 cycle V2 kit on our MiSeq at Auke Bay Labs.

Transferring data files from BaseSpace (in which each sample has it's own directory):

    # Use rsync to transfer files recursively from diana's laptop to Sedna
    (base) WCRL0001610581:FASTQ_Generation_2024-04-18_20_33_18Z-730363428 diana.baetscher$ rsync -r e*/*.gz 
    dbaetscher@161.55.52.157:/home/dbaetscher/workdir/NFS/rawdata