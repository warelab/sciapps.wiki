* Updates
  * Added checks for input folder with single item inside
    * Thus support workflow building with either fixed a default name or a folder with default name (output id)
  * Updated platform guide for the new 'My workflow' page and new 'Load a workflow' page
  * Prototyped a variant calling workflow
    * Push to public site after fine tuning (add evidence support to platypus, add filtering to bwa-mem, etc)
* Working on
  * A microbe assembly workflow
    * Need to install on ascutney
    * Follow up on creating Singularity images for running on Stampede
      * A related question, can we support Stampede2 app on the public site? This will require archiving the results to data store or SciApps
  * Updating the methylation workflow
  * Divide list into pages with 50 maximum (or 20?)
  * Metadata as tooltips on the workflow diagram (mostly CSS)
* Planning
  * Add 'My jobs' page for user to load the job into History panel for building workflows
    * Divide list into pages
    * Will only capture jobs executed at SciApps


