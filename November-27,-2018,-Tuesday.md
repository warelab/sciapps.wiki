* SciApps RESTfull API
  * Using https://metacpan.org/pod/Dancer::Plugin::Swagger
  * Added two links under user on de.sciapps.org and de2.sciapps.org
    * Get to the swagger page for checking endpoints
    * Get a token for running curl
  * List of endpoints
    * workflow/new is for saving a workflow to the SciApps database
    * workflowJob/new is for creating a workflow in the SciApps database
    * workflowJob/run/new is for submitting a workflow to run (coded this way for fast rendering the diagram)
* Example steps for submitting a job through curl/swagger
  * Log into de.sciapps.org and get a token
    * Token received from Agave CLI won't work since a different client is used between SciApps and Agave CLI
  * curl -X POST -sk -H "user: lwang" -H "Authorization: Bearer $AGAVETOKEN" https://de.sciapps.org/job/new/ConvertTraitID-0.0.3 -F "fileToUpload=@tmp/job.json"
    * {
        * "sid": "Sorghum",
        * "header": 0,
        * "trait": "agave://data.iplantcollaborative.org/sciapps/example/gwas/height.txt"
    * }
  * On Swagger
    * https://de.sciapps.org/doc/?url=/swagger.json#!/default/post_job_new_id
    * id: ConvertTraitID-0.0.3
    * paramsFromUser: {"sid": "Sorghum","header": 0,"trait": "agave://data.iplantcollaborative.org/sciapps/example/gwas/height.txt"}
* Example steps for submitting a workflow through curl/swagger
  * Log into de.sciapps.org and get a token
  * curl -X POST -sk -H "user: lwang" -H "Authorization: Bearer $AGAVETOKEN" https://de.sciapps.org/workflowJob/new -F "fileToUpload=@tmp/workflow.json"
    * {
      * "wf_step_0:header": "0",
      * "wf_step_0:trait": "agave://data.iplantcollaborative.org/luj/sci_data/data/height.txt",
      * "wf_step_1:sid": "agave://data.iplantcollaborative.org/shared/iplant_training/GWAS_Sorghum_LWCN/C_associate_traits_and_markers/myStudy_mergedSNPs.filt.c9_cleaned.hmp.txt",
      * "wf_step_1:extracols": "11",
      * "wf_step_1:headlines": "1",
      * "wf_step_0:sid": "Sorghum",
      * "wf_step_1:trait": "wf_step_0:ct",
      * "_derived_from": "5fb15c8f-0d38-4ec3-9b0e-392b59f08883"
    * }
  * curl -X GET -sk -H "user: luj" -H "Authorization: Bearer $AGAVETOKEN" https://de.sciapps.org/workflowJob/run/$WORKFLOW_ID
    * WORKFLOW_ID is from previous call
  * On Swagger
    * /workflowJob/new
    * {   "wf_step_0:header": "0",   "wf_step_0:trait": "agave://data.iplantcollaborative.org/luj/sci_data/data/height.txt",   "wf_step_1:sid": "agave://data.iplantcollaborative.org/shared/iplant_training/GWAS_Sorghum_LWCN/C_associate_traits_and_markers/myStudy_mergedSNPs.filt.c9_cleaned.hmp.txt",   "wf_step_1:extracols": "11",   "wf_step_1:headlines": "1",   "wf_step_0:sid": "Sorghum",   "wf_step_1:trait": "wf_step_0:ct",   "_derived_from": "5fb15c8f-0d38-4ec3-9b0e-392b59f08883" }
    * /workflowJob/run