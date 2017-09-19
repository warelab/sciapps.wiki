* Way to the community version
  * Need to handle more Authorization code
  * Need to save both access and refresh tokens and retrieve them for following operations 
    * Check job status
    * Submit next job
* Issues
  * [When to replace public workflow link with build workflow link?](https://github.com/warelab/sciapps/issues/79)
  * [example_data to brie, brebiou, and halcott](https://github.com/warelab/sciapps/issues/80)
  * [Can drag and drop link be different with click?](https://github.com/warelab/sciapps/issues/81)
  * [can h5ai hide hidden folder?](https://github.com/warelab/sciapps/issues/82)
  * [Diagram is responding to the last one if concurrently running more than one workflow](https://github.com/warelab/sciapps/issues/83)
  * SSL certificate will expire in 90 days, it gets automatically renewed on halcott but not on brebiou due to Apache setup?
* Changes for the federation version
  * Mounted wildcat to brie7, ascutney, halcott, brie, and brebiou
    * Archiving is no longer needed
    * files-import is no longer needed to bring data to web server
    * example_data is no longer needed to be held on web server
    * Results, inputs and all binaries will be available in the right panel (or through link) immediately after launching 
      * The link won't appear until completion, which is good
      * Its possible to get the link to the results folder from the output file link ([Is this GOOD?](https://github.com/warelab/sciapps/issues/84)?)
  * Completely adopted pipelining idea
    * Avoid unnecessary data transfer for running automated workflows
    * Avoid unnecessary data transfer when building workflow (need to adopt the drag and drop idea)