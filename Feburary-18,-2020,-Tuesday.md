* Search
  * GUI search
    * "A B" search A+B
    * Search for input file name is supported
  * Web API
    * "A+B"
    * Search for input file name is also supported
* Annotation Scripts
  * gffread -T Zea_mays.AGPv4.33.gff3 -o Zea_mays.AGPv4.33.gtf
  * STAR --runMode genomeGenerate --runThreadN 16 --genomeDir Zea --genomeFastaFiles genome.fa --sjdbGTFfile annotation.gtf
  * ARGS="--outFileNamePrefix ${rb}. ${outFilterType} ${outFilterMultimapNmax} ${alignSJoverhangMin} ${alignSJDBoverhangMin} ${outFilterMismatchNmax} ${outFilterMismatchNoverReadLmax} ${alignIntronMin} ${alignIntronMax} ${alignMatesGapMax} ${outSAMunmapped} ${sjdbScore} --quantMode TranscriptomeSAM GeneCounts"
  * STAR $ARGS --genomeDir $ref \
	--readFilesIn $data_a $data_b \
	--readFilesCommand zcat \
	--runThreadN $numThread \
	--outSAMattributes NH HI AS NM MD nM jM jI --limitBAMsortRAM 10000000000 --outSAMtype BAM SortedByCoordinate
  * STAR encode option: https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf
* Data
  * B73: /iplant/home/shared/maizecode/released/B73/Long_Rampage
  * NC350: /iplant/home/shared/maizecode/released/BC350/Long_Rampage
  
  