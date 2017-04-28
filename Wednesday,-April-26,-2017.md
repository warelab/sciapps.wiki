* New items
  * Working on setting archive as false
  * Resolved bugs on output url in history panel (just file name no path)
  * Need to resolve bugs in building workflow from jobs re-run from workflow (no connections among jobs)
  * Need to figure out why PCA is not running
    * jobs-history 3438421142804753945-242ac115-0001-007
    * Job accepted and queued for submission.
    * Input staging is current paused waiting for a system containing input data to become available. If the system becomes available again within 7 days, this job will resume staging. After 7 days it will be killed.
  * Need to (temporarily) disable 'Save' for running workflow
    * Because a running workflow will be saved as 'my_workflow' (default), when loaded, it will not load job history, not show job status on diagram. This could be related to the building workflow bug
    * Ideally, we should allow saving a running workflow? Output folders are not yet built for un-submitted jobs!
  * Save workflow
    * Should we move 'workflow name' and 'workflow description' to a popup window when user click on save?
* Optimization
  * Need to support direct link, which will resolve the tutorial link above!
    * Not completely done, direct link works (workflow not check), can not utilize forward/backward browser button
    * Might need to split App component to leftbar, main, and rightbar (hold on for now)
  * Database rebuilt after updates
    * Need instructions to dump and reload old contents (if possible, depends on specific schema modifications) 
  * Load workflow
    * Need to clear out current history panel to make sure steps are consistent between workflow forms and job histories
    * Should warn user that history panel will be cleared out and give them option to save it before loading
  * CSS modifications
* TACC Workflow
    * Use RNA-seq workflow as an example
    * All apps run at TACC Stampede
    * For job and workflow, outputs will be saved to sci_data
      * Working on setting archive as false and move data manually with agave import
      * Need to work with Tony to make sure sci_data is automatically linked to TACC's resource server 
      * If not, set up a storage system (data.cyverse-cshl.org) at TACC (similar with data.sciapps.org)
* SciApps Web API
  * Code is already in place
  * Just need documentation and systematic design
  * Might need to add new API end points depending on community inputs
    * Take the JBrowse-Galaxy use case to see whether we need to add new end points
* Not discussed
  * Remove credentials from repo
  * Update queryGramene, Maker
  * Support job history checking for debugging
  * Direct link no longer working for local version
  * Browse Data Store will default to public (to user if log in? and change user to home?)
  * Can only save a workflow that is newly built (can not save running workflow or loaded workflow)
  * Files link not clickable
  * Renaming workflow/changing description for private workflows