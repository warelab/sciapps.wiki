* Released BSA workflow 
* Chipseq workflow?
  * https://de.sciapps.org/?wf_id=20e07e33-8154-48ba-809a-af1c3dd58536
  * Xiaofei: https://de.sciapps.org/?wf_id=05467a27-8ea0-46f4-b909-055c13ae20a2
  * Results are different and annoPie failed
  * Need to generate signal tracks for Browser as well
* Popup blocker?
  * Not necessary
* Test workflow builder
  * How do we pass job ids in json array?
    * ["8461953637600858601-242ac119-0001-007","5301085650147733015-242ac119-0001-007"]
  * Workflow appeared in my workflow list but its empty
  * Currently only taking SciApps job_id, will add support for Agave id but just searching local database
    * Add Agave job to local database is dangerous since maizecode user not necessary has right to access the job
  * Fixed and pushed to public site for building workflows from agave ids (assuming jobs are submitted on SciApps)
