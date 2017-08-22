* How do we support workflow running @ TACC Stampede?
  * At App level, e.g. RNAseq and Chipseq are set to run at TACC
  * Data are pulled from Data Store
  * Results are archived back to user's sci_data
     * Need to set up a storage system for archiving (add user name to it?)
     * URL from agave for defined outputs?
     * How do we make archiving decision automatically based on app?
     * Is it possible to optimize archiving? e.g. leave intermediate results on Stampede
* Other questions
  * Can we remove the email field from the app form? If we can get email from login user
  * Set a 10 MB upload limit on file: https://stackoverflow.com/questions/28605393/size-limit-for-file-upload
  * For job submission, retry if Agave is not responding
    * Try three times with an interval of 3 minutes
    * Adding following status to the job for speeding up loading the status page
       * "Trying to submit"    
  * Output URL bugs, development priority
  * Add a direct link to workflows?