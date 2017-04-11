* Load workflow is fast since all jobs are saved into database
  * Not associated with user for now, can be added for user job management
  * Can we load a job into the history panel? all?
* Building workflow is slow
  * Calls Agave files-list, can be replaced by taking outputs from local App json
  * Calls Agave jobs-list if job is not in Database (rare only if rebuild database)
* Database rebuilt after updates
  * Need instructions to dump and reload old contents (if possible, depends on specific schema modifications)
* Load workflow
  * Need to clear out current history panel to make sure steps are consistent between workflow forms and job histories
  * Should warn user that history panel will be cleared out and give them option to save it before loading
  * Save all jobs in the history as a unit (not supported now) 
* Duplicated history
  * Not sure why
  * Might be fixed by above changes
* SciApps Web API
  * Code is already in place
  * Just need documentation and systematic design
  * Might need to add new API end points depending on community inputs
    * Take the JBrowse-Galaxy use case to see whether we need to add new end points