* Attendee: Liya, Jerry
* Discussion
  * Commit dev1 to de
    * Hold on for public apps
    * Need to save results back to sci_data
    * Need to resolve Agave Jargon issue for efficiently handling intermediate results
  * Merge dev1 with master
    * Allow login thru CyVerse on SciApps
    * Allow job submission anonymously (might want to revert later on)
    * Allow access public data anonymously
    * No support for public data
  * Workflow sharing
    * Next priority after merging
    * No longer support download/load workflow?
    * Support sharing workflow with another CyVerse user
      * Support making a workflow public
      * Single workflow json an ids are saved to user record
      * Need a way to autocomplete user name for sharing (load all CyVerse users? API?)
      * How to handle public workflows? Add them to user record
  * Bugs
    * Duplication of jobs (when creating a workflow) will be gone after merging