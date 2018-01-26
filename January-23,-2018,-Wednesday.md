* New features
  * Add 'Can't authenticate to the system' when system is under maintenance
* Bugs fixed
  * The 'Refresh' button for the file browsing window
  * Tony needs to add rules to set correct permissions to folders that moved to sci_data: https://pods.iplantcollaborative.org/jira/browse/DS-246
* Bugs
  * Takes very long to be able to save a submitted workflow. The engine is waiting for all jobs that are ready to be submitted to be submitted 
  * For the diagram, before the two jobs that have the same output name get registered in Agave, the output nodes got collapsed together. But when they get registered, the two output nodes are separated 
  * When testing chip workflow, duplicated jobs are submitted to cluster but not tracked by SciApps (might not be related)   
  * Archiving error when iRODS is busy (might not be related) 
* Possible improvements
  * Add hint for 'enabling SciApps service' from user portal when sci_data folder is not found
