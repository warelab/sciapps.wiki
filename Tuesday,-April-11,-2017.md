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
* TACC Workflow
    * Use RNA-seq workflow as an example
    * All apps run at TACC Stampede
    * For job and workflow, outputs will be saved to sci_data
      * Need to work with Tony to make sure sci_data is automatically linked to TACC's resource server 
      * If not, set up a storage system (data.cyverse-cshl.org) at TACC (similar with data.sciapps.org)
* What will happen if user hasn't add 'SciApps' service?
  *
  * sci_data folder is not created
  * Need to direct user to the tutorial page for adding the service
* Things not discussed
  * Need to change the manual link in CyVerse user portal from ask to a page on SciApps (need direct link)
    * After requesting the service, it will be in pending status for a few minutes, refresh to see it in the list
    * sci_data folder is created but not shared with maizecode (could be shared with myself since I own two accounts?)
    * The sharing information is not shown in DE (same with CoGe)
  * Need to support direct link, which will resolve the tutorial link above!
  * One minor issue is to speed up loading the front page
  * Add a refresh button for file browsing
  * Optimize bundle.js for fast loading?
  * Can we select the file (box) when click on the filename? I know, for folders, we want to open it
  * Need to optimize outputs loading when clicking on job name (not necessary to talk to Agave if we are only listing defined outputs)