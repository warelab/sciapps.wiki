* Moved Swagger link from Login to Tools
  * Unless submitting jobs/workflows, the token is not needed
* CyVerse meeting
  * A private Agave storage system can be set up to host ref data
    * Agave apps can access the system via direct link
  * IGB integrated with the CyVerse Data Store via Agave
  * The new modules load will be just calling the new Singularity images
* Metadata issues for Sorghum data
  * Missing replicate number for each library
  * RNAseq data is named as G3AHR1_R1, etc
  * Tissues are all labeled as root, instead of root tip, intermediate root, lateral root
    * Could just take root tip as root
    * Add missing metadata (e.g. replicate number) to the library
* Metadata
  * Update API endpoints for workflow updates
  * Pass the plist variable to API
  * In the backend, the variable will be parsed and pushed to the metadata table and linked to the workflow
  * On the interface for MaizeCODE, we need a metadata button
  * Add SorghumBase, SB_
* Add a file browsing page?
  * Browser user's data in CyVerse Data Store (sci_data)
  * support genome browser link
  