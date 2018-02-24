* Issues
  * Final fix in delay of saving running workflow by saving immediately
* Improvements
  * maxCardinity
  * Building arbitrary workflows
  * Load app form over diagram?
  * Avoid staging too much data at one time, especially with replicates? Maybe we should only submit 2nd (or 3rd) job when 1st (or both 1st and 2nd) job is running so that we are not staging more than 1 (or 2) jobs at the same time
  * Allow 'job name'?
  * Run as maizecode user? since we can't afford concurrent staging? But might be blocked by Agave so not a good idea
* Atmo
  * Remove iRODS component (also on de.sciapps.org, we can create the sci_data folder in the backend)
* API
  * Swagger + MySQL
  * Focus on the workflow level with curls for list, status, submit, cancel, delete
  * Command line SDK?
  * Use metadata to check pair-end reads for job submission?   