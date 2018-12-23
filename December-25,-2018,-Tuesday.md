* Improvements
  * For job API, can we add job name, also to the interface
    * For the interface, replace email with user provided job name
    * When not provided, use first input (without extensions, trim .XX.YY) + App name
    * If no input, use App name
    * Change "App name" to "Job name" in the 'My jobs' table
    * Add job name to API
  * Push API to the master branch
    * For processing large scale of data locally
    * For analyses that not necessary to be released
  * Redesign 'load workflow' to allow load more than one workflow
    * Use case 1: DE analysis
    * Use case 2: QC of multiple workflows
    * Shall we rename 'load' as 'relaunch' in 'My workflows'?
      * 'Visualization' actually can be used to load multiple workflows one by one to the History column
  * For MaizeCODE RNAseq, if one replicate QC failed
    * We will need to rerun the QC
    * Construct a new workflow
    * Save the workflow
    * Replace the "SciApps id" of the read1 of rep1
    * Possible improvements
      * Improve MCrna to quit early when an error occurs
      * Turn off verbose outputs of all tools if possible otherwise hard to debug from the error file
