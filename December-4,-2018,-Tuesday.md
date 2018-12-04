* Improving API for looping through a folder of folders
  * Only define changed parameters or inputs
  * Combine workflowJob/new and workflowJob/run
* Following endpoints are not provided since they are done at the Javascript level
  * API for building a workflow given an array of job ids (SciApps id?)
    * API for adding steps to a workflow?
    * API for removing steps from a workflow?
    * API for replacing steps in a workflow?
  * API for getting mermaid xml given a workflow id
* Following endpoints are postponed since they are simple MySQL queries
  * API for statistics
    * Number of jobs (per user), list is there but not providing counts
    * Number of workflows (per user), list is there but not providing counts
    * Number of times a workflow is executed



