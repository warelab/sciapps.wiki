* Create a new branch for testing scalability on de.sciapps.org
  * Archiving back to DS (data.iplantcollaborative.org/user/sci_data/job_folder/)
  * Making job folder public: files-pems-update -u public -p READ -S data.iplantcollaborative.org maizecode/data/
  * Changing Diagram and Right panel URL: https://agave.iplantc.org/files/v2/download/maizecode/system/data.iplantcollaborative.org/maizecode/data/
  * Future improvements
    * Manual archiving and delete everything after workflow done
    * Use user instead of maizecode to run the public app on Stampede?
* Completed on dev1
  * Remove the email field from the app form and changed it to notification button (Yes or No)
  * Set a 10 MB upload limit on file: https://stackoverflow.com/questions/28605393/size-limit-for-file-upload
  * For job submission, retry if Agave is not responding
    * Try three times with an interval of 3 minutes (change to 1 minute?)
    * Disable entire row if Agave is not responding
    * If workflow fails at any step, display error message "Step ? failed at submission, Agave might be under maintenance!"    
  * Output URL bugs in both diagram and history panel
    * Ignore for now, re-run workflow to fix current workflows
    * Diagram is fixed
  * Added direct link to workflows: https://dev1.sciapps.org/?wf_id=Association
