* Issues
  * FastQC
    * Need to change output as fastqc.html
* Interactive visualization
  * Created a **vi** folder under results (**vi2** for brie)
   * At runtime
    * Created a job folder under **vi**
    * Uncompress the tgz file to the results/vi/job_folder with -C 
    * Provide the updated link for visualization
  * Update /etc/httpd/conf.d/data.sciapps.conf to reflect **^results/vi/**
* Tripal
  * More complicated than thought
  * Need to figure out how its integrated with Galaxy