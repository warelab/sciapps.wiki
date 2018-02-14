* Fixed
  * For the collapsing node issue: node name for mermaid is the concatenation of app name and agave job id, which is empty before the job is registered with Agave.
    * This is fixed by replacing the agave job id with a random job id we generated. 
    * The random id is also kept in the database even after we register the job with agave and got the agave job id back since the random id exists in the whole process of workflow
  * For delays in saving a running workflow
    * This is fixed but the new issue is that the two workflows submitted subsequently will interfere with each other (more by the old one)
    * One way to solve this is to save the workflow while submitting, so in this case the workflow save button just provide a chance to modify name and description (we might need to change the save button to 'Saving' then 'Modify'?)
* Discussed
  * Support maxCardinity on the interface for adding multiple inputs
    * Alternately we can change the file browser window to allow select more than one input and pass them as comma separated line
    * But this will trigger supporting the tree browsing support since inputs might need to be from multiple folders
    * This will also trigger changes needed for the workflow diagram
  * Dancer
    * We could use axios to talk to Agave directly (bypass Perl SDK) but still need to have dancer running for observing Agave notifications
    * Otherwise we can replace Perl with PHP residing in apache directly without something like dancer, the perl web framework
    * Dancer's issue is that we can not host multiple domains on one server
  * React updates discussion
    * Router that will trigger many interactive updates
    * Authentication that will also trigger many interactive updates
    * Redux, reducer, Reflex
  * Papers
    * PEARC due sometime march
    * Lessons learned draft due this week
