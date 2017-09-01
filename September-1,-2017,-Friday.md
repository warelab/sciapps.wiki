* Create a branch for archiving back to Data Store
  * Mainly for supporting RNAseq and Chipseq workflows
  * May put it on production if the paper gets out
  * Need to change output url with Agave links (folder needs to be public through Agave)
  * Need to sort out how to power Shinny app and BioDalliance 
    * Very hard to do since they are both reading the data on server directly
    * Might be possible to copy the data to server (wget? inside shinny script?)
* Background
  * Converting to user centric is hard (user submitting job instead of maizecode)
    * Need to figure out how to authenticate with Agave
    * Need to rely on public apps and systems, need to figure out the permission on jobs
    * Easy to run Stampede and access users data
    * Easy to put on Atmosphere/Jetstream
    * Supports user private apps easily
  * Federation version is good for workshops
    * No queue issue
    * Data load very fast
    * Easy share 