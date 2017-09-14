* Community Version
  * Archiving
    * No path specified: Use Data Store: archiving/jobs/...
    * Agave improvement to pick data from local (if replicated)
  * Link for downloading and analysis 
    * Public
      * Make output folder public with Agave
      * So everything is consistent with SciApps
      * Link for workflow
      * Build a new Shiny app/Genome Browser to support these links
      * Can't uncompress maker output but it is good since we need to move the data to Shiny server
    * or use SciApps to authenicate?
      * Overhead is we have to use SciApps to check  
      * Not a good idea for now
  * Authenication
    * Use Agave to authenicate
      * Saved username, access token and refresh token
      * Email notification (changed to original)
    * Server management
      * Mounting wildcat to the SLURM cluster, need user id be the same among all servers
      * Dolan servers to support DNA subway
      * Need to push pipelining idea to production once paper is out or accepted
* SciTeam talk in 6 weeks
  * Should be able to demo