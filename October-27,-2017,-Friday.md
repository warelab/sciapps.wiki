* New thoughts on the Community version
  * We don't need to enforce defining outputs with default output names
  * We will list all outputs in the right column
  * We will allow building workflows with all existing Agave apps
  * However, if output name changes, the workflow will not run
  * This will make it easy to handle duplicates
  * This is compatible with the workflow built with enforced filenames
* Still need to think about how to relax on enforcement that makes workflow completely reproducible
  * One idea is to use job_id.output_id.filename
  * job_id helps resolving replicates, it can be know from folder name at run time
  * out_is is captured by workflow json so filename can be variable
  