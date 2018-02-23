* Issues
  * Final fix in delay of saving running workflow by saving immediately
* Improvements
  * maxCardinity
  * Building arbitrary workflows
  * Load app form over diagram?
  * Avoid staging too much data at one time, especially with replicates?
  * Allow 'job name'?
  * Run as maizecode user? since we can't afford concurrent staging?
* Atmo
  * Remove iRODS component (also on de.sciapps.org, we can create the sci_data folder in the backend)
* API
  * Swagger + MySQL
  * Focus on the workflow level with curls for list, status, submit, cancel, delete
  * Command line SDK?
  * Use metadata to check pair-end reads for job submission?   