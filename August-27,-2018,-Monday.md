* Difficult in using job instead of simple copying
  * Coordination among webhook
  * Switch back to simple copy and uncompress
* Protocols
  * Rewrote the association workflow
    * Liftover v1 to v3
    * Fixed multiple bugs related to compression
    * Need to update the visualization part for GWAS output once the platform is ready
    * Need to rerun on public site once updated and update the link to nt5.log
    * Other things to consider
      * Implement GBS and compare with the liftover
      * Implement PLINK to construct a subset
      * Implement GATK for ARPA-e data (one set) and experiment with GVCF
  * Annotation part pending