* Community version
  * Use 'Data Commons' landing page directly for links to outputs
    * http://datacommons.cyverse.org/browse/iplant/home/lwang/sci_data/results/test2
  * Use ichmod to make the test2 folder accessible to anonymous users
    * export IRODS_ENVIRONMENT_FILE=/usr/share/httpd/irodsEnv
  * We will archive job results back to the sci_data/results folder
  * For the App panel
    * We will categorize the public apps that are 'curated' (e.g. GWAS, and Methylation)
       * We will use categories consistent with the public version
    * We will add two more categories: private and public (make them appear on top)
* Public version
  * Done: Fix bugs on saving workflow names and descriptions
  * Add 'Search' to both 'My workflows' and 'My jobs'
  * Add 'Delete' to 'My jobs'
* Plant Genomes and Biotechnology ToDos
  * Configure SLURM to allow more jobs to be run
    * Check whether sciapps.org is linked to **lwang** or liyawang
    * Changed from 46 to 64: sudo sacctmgr modify QOS set MaxCPUsPerUser=64
  * Will MAKER fill temp folder?
    * Verify with Peter