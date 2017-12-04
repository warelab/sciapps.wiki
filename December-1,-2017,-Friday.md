* Connection between community version and public version
  * The community version will archive results into /iplant/home/user/sci_data/results/toolName-submitTime-randomChars
    * We need to create the folder and Agave will dump results there if archive is true and archive path is provided
    * The folder name is set so that user can find them easily from the public version
  * The community version will handle heavy lifting (e.g. FastQC, SNP calling, Bismark, Alignment, etc)
  * The public version will handle light lifting and visualization (e.g. MultiQC, GWAS, Manhattan plot, Genome Browser? Methylkit, etc)
* Such design will allow us to use tools in DE to construct workflows and tutorials
    * We will develop workflow (on the community version) only when necessary?
* Possible improvements
  * Modify login interface
  * Add Categories for curated apps?
    * Still keep private and public apps on top
  * Enable sharing on the 'My workflows' page?
    * Ask user to enter another user's CyVerse username or implement something like DE?
    * Can we share data, and system (if private) through Agave?
      * Data is possible but confusing, thinking about 'Shared with me' function in DE that we don't support
      * System sharing is tricky: Does user want to share? Also we need to read into the app json for it?
* Metadata
  * We can add metadata in DE or bulk upload
  * We don't need to manually handle the metadata!
  * We need to change input link and output link to Data Common links (currently has bug) 
* MaizeCode demo
  * Add a demo dataset to maizecode folder
  * Add bulk metadata to the file: https://www.youtube.com/watch?time_continue=4&v=lrKDVEulci4
  * Construct a workflow (star index, align)
  * Demo the workflow and diagram
    * Analyzing all on the Cold Spring Harbor server (Probably not)
    * Publishing workflow to CyVerse (Re-analysis?)
    * Adding metadata
    * Display diagram and metadata