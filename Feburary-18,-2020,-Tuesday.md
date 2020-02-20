* Search enhanced
  * GUI search
    * "A B" search A+B (replacing 'AorB' as default)
    * Search for the input file name is supported
    * ""A B"" is also supported (in api it is done automatically)
  * Web API
    * "A+B"
    * Search for the input file name is also supported
  * For both GUI and web API, we are not supporting 'AorB'
* Annotation Scripts
  * gffread -T Zea_mays.AGPv4.33.gff3 -o Zea_mays.AGPv4.33.gtf
  * STAR --runMode genomeGenerate --runThreadN 16 --genomeDir Zea --genomeFastaFiles genome.fa --sjdbGTFfile annotation.gtf
  * STAR --genomeDir /path/to/genome/dir/ --readFilesIn /path/to/fastq/read1.fastq.gz /path/to/fastq/read2.fastq.gz --readFilesCommand zcat --outSAMunmapped Within --outFilterType BySJout --outSAMattributes NH HI AS NM MD nM jM jI --outFilterMultimapNmax 20 --outFilterMismatchNmax 999 --outFilterMismatchNoverReadLmax 0.04 --alignIntronMin 20 --alignIntronMax 300000 --alignMatesGapMax 300000 --alignSJoverhangMin 8 --alignSJDBoverhangMin 1 --sjdbScore 1 --runThreadN 12 --limitBAMsortRAM 10000000000 --outSAMtype BAM SortedByCoordinate --quantMode TranscriptomeSAM GeneCounts
  * STAR encode option: https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf
* Data
  * B73: /iplant/home/shared/maizecode/released/B73/Long_Rampage
  * NC350: /iplant/home/shared/maizecode/released/BC350/Long_Rampage
  
  