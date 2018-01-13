* Possible bugs and improvements in community version
  * Done: Clean up apps list on dev1, e.g. beta apps shouldn't show up
  * Private app forms not showing up sometime and need refreshing
  * User is Logged out after a while but still showing logging in with no private apps showing up
    * Can/shall we refresh the token automatically?
  * Can we save or do we want to save running workflow automatically?
    * If not, it seems that we can not build workflow from pending jobs.
  * Done: Can we simply use de.sciapps.org to point to the same folder?
    * Do we need to modify any paths/URLs? 
    * de and dev1 are both pointed to /home/zlu/project/AgaveWeb/MaizeCode/agavedancer/public (/usr/local/apache2/conf/httpd.conf) but showing different contents
* Finished
  * Move workflow name and description to the "Save" button on the diagram
  * Added matched job number from history panel to workflow diagram
  * Added button for direct visualization of workflow diagram of both public and private workflows
    * Job history will be loaded as well if not yet
  * Default workflow diagram to LR and added option for redrawing TD
  * Running workflow can now be saved for pulling up the diagram again
    * Makes it possible to run multiple workflows at the same time