* Resolve local data processing bottleneck
  * Change path of example data to pipeline location (1970491483740115431-242ac113-0001-007)
    * https://agave.iplantc.org/jobs/v2/1970491483740115431-242ac113-0001-007/outputs/media/examp
  * Create a copy of example data folder at /scratch/tacc/jobs/maizecode/job-1970491483740115431-242ac113-0001-007-tnrs-02
* Storing live workflow is not easy
  * Need to keep tracking status, need to hold development
  * Reopened diagram need a few minutes to be responsive? Need to check, if true, then this is not a bug
* While building pipeline, it is not utilizing the pipeline ideas and data are copied from halcott
  * This is fine
  * Major improvement will come from enabling building workflow without pre-run each step
    * Possible if we can generate the json? Is there dependency on jobs?
* Meeting abstracts
  * Genome Informatics
    * SciApps
  * Genome Biotechnology
    * Sorghum Encode