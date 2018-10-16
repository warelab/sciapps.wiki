* Kbase training
  * Use Methylation workflow
* Re-built apps
  * Created indexes for BWA, STAR, GATK for following genomes
     * Arabidopsis, Sorghum, Maize, Human, Mouse
  * Need to build indexes for Bismark, Bowtie, and Bowtie2
  * Need to update current apps
     * App should be named as Name + version, without execution system name
     * App wrapper script should define cPath (for container) and myPath (for genome services)
  * App time needs to be reduced from 48 hours to 8 hours (or less or more) to speeding up queue
  * Should use concise output name for easier visualization
* Need to make user branch public after merging updates from maizecode branch
