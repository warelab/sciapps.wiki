* Multiple inputs
  * Test with MultiQC
    * Results ok but Data Common landing page permission is not set correctly
    * Inputs are not deleted so wrapper script needs to be modified
      * Inputs are not passed because a backward slash at the end of the link needs to be removed
      * How are inputs passed to input_id1? Will it work for ordered paired-end reads?
        * Inputs are passed as an array
      * input_id2, input_id3, ... need to be removed from app JSON
    * Make "+" disappear when maxCardinity is reached
    * Add "-" for removing
* Limit concurrent jobs with a global variable that counts submitted jobs not passing staged step 
* Remaining topics for Friday