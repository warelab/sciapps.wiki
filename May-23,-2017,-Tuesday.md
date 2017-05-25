* Archiving false is a must
  * Even if we archive the results to the same cluster and mount it to the web server
  * Agave will still try to copy the data back to TACC then to CSHL cluster!
* Archiving false
  * Not much code change on javascript
  * Dancer code change (lib/iPC/SciApps.pm)
  * Manual copying results once job is done
  * Routine cleaning up cluster is needed (72 hrs, use Agave or work with Peter)
* First step of the MaizeCode workflow (RNAseq, ChipSeq)
  * A better idea is to provide inputs with the same names (on halcott) but only with path to the resource server?
    * The wrapper script of the first app will check file size then use icommands to move the input data
    * No need to create a separate app ! (and the path can still be accessible with some tricks?)
  * Create a private app to move data from CyVerse resource server at CSHL to cluster
  * Rename inputs as fixed default output names (ref, R1, R2 etc)
  * Run workflow as usual
* TACC
  * List output through Agave file URL? Token?
  * First step is not necessary (Ask Tony to set up TACC resource server?)
  * Archiving false still good (need to think about how to delete it)
* Live workflow - How do we go back and load the diagram after moving away from the submit forms?
  * Now already supporting check history of each job
  * Maybe the more generalized question is how to associate running jobs and workflows with user
    * For jobs, its easier since each one already has a job name
* Bug
  * Black color is shown when job is queued, archiving, and other status?
