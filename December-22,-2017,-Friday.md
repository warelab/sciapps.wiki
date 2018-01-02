* Thoughts
  * Launch workflow from the diagram?
  * Can we identify identical jobs so avoid running again?
    * Search for user's job?
    * Hard to implement since we need to add inputs & parameters to database for fast search
    * Will database (MySQL) support json file as a field
    * Or we can generate a hash with inputs and parameters
  * Why analysis number is not shown in a diagram?
    * Can be added
  * Can we preview things inside a folder for the history panel? It's pretty hard to select replicates since we hide them there
    * Or we support modifying job name when user submits a job
    * A better idea is that we can use ls or ils to 'preview' the content of the folder as a tooltip
  * Can we get a workflow building page like DE (or fancier)?
    * Allow user to add apps (mermaid app node and file node)
    * Allow user to match input with predefined output (mermaid link)
    * By combining selection in the left panel and mermaid online editor?
    * We need to divide app build form to "Build from History" and "Build from Apps"