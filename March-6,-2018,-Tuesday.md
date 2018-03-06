* Re-engineer the interface and workflow engine with output ids as prefixes
  * Before job is completed
    * Output id is used in the diagram, its replaced with output filename once done
    * History has no display of output filename before a job is completed
* Workflow JSON contains just output ids, not output filenames
  * Loading a workflow will need to find real output filenames
* Prefix modifications are almost done, need to verify
* Will need to add global variable to control total jobs in staging 