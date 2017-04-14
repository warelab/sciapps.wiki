* Building workflow is slow
  * Calls Agave files-list, can be replaced by taking outputs from local App json
  * Calls Agave jobs-list if job is not in Database (rare only if rebuild database)
  * Fixed
* Duplicated history
  * Not sure why
  * Might be fixed by above changes
  * Fixed
* What will happen if user hasn't added 'SciApps' service?
  * sci_data folder is not created (empty)
* Need to change the manual link in CyVerse user portal from ask to a page on SciApps (need direct link)
  * After requesting the service, it will be in pending status for a few minutes, refresh to see it in the list
  * sci_data folder is created but not shared with maizecode (could be shared with myself since I own two accounts?)
  * The sharing information is not shown in DE (same with CoGe)
* Optimization
    * One minor issue is to speed up loading the front page (grunt package! which will compress bundle.js)
    * Need to optimize outputs loading when clicking on job name (not necessary to talk to Agave if we are only listing defined outputs)
