* Restful API discussion (Liya, Zhenyuan, Andrew)
  * Using cyverse_store branch (user approach)
    * Visualization still works since we used icommands (maizecode user) to copy data
  * API for launching a job given a job json (register in SciApps database)
  * API for building a workflow given an array of job ids (SciApps id?)
    * API for adding steps to a workflow?
    * API for removing steps from a workflow?
    * API for replacing steps in a workflow?
  * API for returning a workflow json given a workflow id
  * API for submitting a workflow given a workflow json
    * Enhance with updating inputs/parameters?
    * Enhance with looping?
  * API for getting mermaid xml given a workflow id
  * API for statistics
    * Number of jobs (per user)
    * Number of workflows (per user)
    * Number of times a workflow is executed
    * Number of users