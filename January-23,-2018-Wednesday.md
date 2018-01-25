* New features
  ** Add 'Can't authenicate to the system' when system is under maintenance
* Bugs
  ** Takes very long to be able to save a submitted workflow. The engine is waiting for all jobs that are ready to be submitted to be submitted
  ** For the diagram, before the two jobs that have the same output name get registered in Agave, the output nodes got collapsed together. But when they get registered, the two output nodes are separated.
  ** When testing chip workflow, duplicated jobs are submitted to cluster but not tracked by SciApps (might not be related)
  ** Archiving error when iRODS is busy (might not be related)
