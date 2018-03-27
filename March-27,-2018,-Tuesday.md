* Issues
  * Fixed issues related to displaying folder output in the right panel (e.g. FastQC, MultiQC, JBrowse_out, etc)
  * Index files are not an issue (bam file will be retrieved before bam.bai file for the workflow diagram)
  * Inputs and parameters are reset after job submission
  * Removed file uploading support
  * Converted back all apps for direct visualization and reconfigured apache (both places in the file)
  * Need to fix sci_data issue: https://pods.iplantcollaborative.org/jira/browse/DS-256
* Server set up
  * Set public site on the master branch
  * Set de on the maizecode branch
  * Rebuilding all workflows for both sites
  * Need to fix brebiou as well, which has mysql installed with the same password
* Improvements
  * Mermaid: https://github.com/knsv/mermaid/issues/580
    * Not sure how to add it
    * Could add "flowchart": { "curve": 'basis'  } to the online editor: https://mermaidjs.github.io/mermaid-live-editor
  * Maximal number of concurrent data transfer: https://unix.stackexchange.com/questions/416498/set-a-limit-on-concurrent-ssh-sftp-connections-to-2-per-user
    * Need to discuss with Rion and Peter