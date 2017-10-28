* New thoughts on the Community version
  * We don't need to enforce defining outputs with default output names
  * We will list all outputs in the right column
  * We will allow building workflows with all existing Agave apps
  * However, if output name changes, the workflow will not run
  * This will make it easy to handle duplicates
  * This is compatible with the workflow built with enforced filenames
* Still need to think about how to relax on enforcement that makes workflow completely reproducible
  * One idea is to use job_id.output_id.filename
    * job_id helps resolving replicates, it can be retrieved from folder name at run time
    * out_id is captured by workflow json so filename can be variable
  * Or we can try job_id/output_id/filename(folder name)
    * In the wrapper script, this is doable
    * When job is submitted, we can decode this in the backend
    * New job will take the folder not just filename?
  * Or we try just output_id/filename
    * Wrapper script can easily code this
    * Workflow json captures both output_id and filename (for display)
    * output_id mapping to filename is one to one
    * We can still display filename on right column and on diagram
    * But we code output_id into the path
    * We rely on user to resolve collapsing filenames
  