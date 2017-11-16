* Accomplished
  * Sub-pages!
  * My jobs page!
* Possible improvements
  * Add start time and finish time to job table 
    * So 'My jobs' page can display them for sorting
  * Add workflow depth when building workflow
    * So we don't need to calculate depth for each step when we need to display the diagram
  * Change url back to homepage when loading a public workflow (instead of workflowRunner)
  * CSS and other minor modifications
    * For subpages and My jobs page
    * Change logout warning to "History panel will be erased but you can reload them from 'My jobs' page"
* Webinar for methylation
  * Use community version
    * Need to make apps public!!!
    * Can add multiQC (need to improve the interface, check galaxy)
    * Can load JBrowse view? (need to check Araport tutorial from Matt)
    * Shall we point de.sciapps.org to brie for the community version?
    * In addition to private and public apps, we need to add curated apps that are public
  * Use public version for backing up
  * Shall we change the topic of the webinar?
    * Assembly and annotation of small genomes
      * Need to integrate more apps
    * Association  
      * Need to add more genomes to the Shiny app
* MaizeCode
  * de-link SciApps and Apps with maizecode repo and synbolic link
    * Create a new branch for public on maizecode repo
  * Create a new Agave system for depositing new Agave apps with files-upload
    * So we don't need to manually update de.sciapps.org
    * Doesn't work since brebiou is behind firewall