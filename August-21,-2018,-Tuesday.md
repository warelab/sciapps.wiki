* Interactive visualization
  * Created a unzip app to unzip multiple files
  * Results are not archived and left on wildcat (avoid failing on large data)
  * The result folder name is added as metadata to the output that needs to be visualized
  * A direct link is constructed with the folder name
  * Visualization job is submitted as soon as user decided to visualize a job and there are certain results that need interactive visualization
* To do
  * Job table should keep the name column when being shrinked (not easy to correct)
  * Also check the workflow table (not easy to correct)
  * Also make sure the buttons above these tables are fixed in place when being shrinked (not easy to correct)
  * Change the 'share a workflow' dialog (done)
    * Then add a screenshot for copying workflow link (done with temporarily changes on de2.SciApps.org, already changed back)
  * For GWAS, adopt Sorghum v3, add GBS pipeline, also consider Rice Galaxy CI
     * Modify app versions (almost done)
     * Shorten output names for all apps?
  * Couldn't access http://datacommons.cyverse.org/browse/iplant/home/shared/terraref
  * Truncate output filename in the history panel?
  * Checkbox grayed out until click on 'i' icon in the History panel?
  * For user workflows, add time?, and reverse order (newer ones first)
  * When a workflow is submitted, it takes a while for them to be registered. Seems like all get registered at once. Is there a way to start the first one? But the workflow works fine!