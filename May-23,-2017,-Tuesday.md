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
  * Or create a private app to move data from CyVerse resource server at CSHL to cluster
    * Rename inputs as fixed default output names (ref, R1, R2 etc)
    * Run workflow as usual
  * Or use the pipeline idea
    * Following job folder is created on ascutney (mounted from brie7) to hold more data for directly feeding (2nd)
      * /scratch/tacc/jobs/maizecode/job-1970491483740115431-242ac113-0001-007-tnrs-02
      * https://agave.iplantc.org/jobs/v2/1970491483740115431-242ac113-0001-007/outputs/media/example_data/...
    * Since subfolders under following folder will be deleted by a cron job if more than 5 days old
      * /scratch/tacc/jobs/maizecode/
    * Further questions for processing large amount of MaizeCode data
      * Shall we mount from wildcat (or from halcott example_data folder) to above job output folder?
      * Shall we create a branch for sciapps to substitute the path? Assuming public MaizeCode data
      * In the mean time, or shall we support running the workflow from the command line instead of through web interface?
  * Or shall we modify the first app and use wrapper script to move the data? e.g. icommands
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
