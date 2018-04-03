* Issues fixed
  * Prompt text for number of jobs in History column, temporary fix
  * Speed up diagram loading by skipping loading output
  * History column is still loading outputs but diagram is not waiting for it
  * For de.sciapps.org, private apps loading is no longer blocking apps category loading
* Postponed
  * NFS mounts become the bottleneck for multiple jobs
  * Might need to rebuild cluster to make data server a head node
    * Staging will be super fast
    * Archiving is skipped
    * Problem is that the data server is mounted to many servers which could become an issue?
    * We probably will need to do it for supporting workshops
* Working on
  * For Methylation, generating bigWiggle file that can be used by deeptools for profile plot and downstream analysis
  * For MNase and RNA-Seq, some coding are needed