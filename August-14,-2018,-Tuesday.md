* Updates on the **View** button
  * Should check whether file is there if clicked
  * A circling image should be shown while checking
* Handling annotation output
  * We have to compress the folder or remove the visualization output
  * How do we uncompress?
    * Can't do it directly with the current implementation
      * Check staging in https://github.com/warelab/sciapps/blob/maizecode/agavedancer/public/javascripts/stores/jobsStore.js
    * Use a job? It will be slow comparing with directly copying
    * Use a php script to uncompress the file then redirect the URL?
      * https://stackoverflow.com/questions/11265914/how-can-i-extract-or-uncompress-gzip-file-using-php
    * Use a different site (like de.sciapps.org) to perform the visualization? Then we need to host a different site or build a different function?