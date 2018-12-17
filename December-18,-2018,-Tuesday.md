* MaizeCode metadata example for B73LongRampage
  * [PRJNA438108](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA438108/)
  * BioProject_PRJNA438108 (sra_project_id: PRJNA438108)
    * BioSample1 (cultivar: B73; tissue: endosperm; replicate: 1)
      * BioSample1Library1 (assay: Long RNA-Seq (LG))
      * [Long RNA-Seq of Maize: B73 Endosperm Rep 1](https://www.ncbi.nlm.nih.gov/sra/SRX3804723[accn])
        * 300282_S1_R1_001.fastq.gz
        * 300282_S1_R1_001.fastq.gz
      * BioSample1Library2 (assay: RAMPAGE (RM))
* Goal to combine metadata to one 
  * Query SRA database with Sample name and BioProject ID to get SRR number?
    * https://www.biostars.org/p/121762/
    * http://bergmanlab.genetics.uga.edu/?p=1072
    * http://bioinfo.umassmed.edu/bootstrappers/guides/main/python_get_sra_run_ids.html
  * Add SRR number to the metadata so that we can pull the data from NCBI
