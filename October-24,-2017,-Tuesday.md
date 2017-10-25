* Upgrade the local version (master branch)
  * Upgrade to MySQL
  * Upgrade sciapps.org to master branch
    * Re-run public workflow
    * Remove results2 folder (temporarily created for archiving) 
* Optimizing the community version
  * No response when log in, need to wait for a while, then click on 'Login' multiple times
    * Is the reason that all apps (private and public) are pulling from Agave?
       * Seems it didn't happen again and login is fast
    * If true, we can modify it with following ways:
      * Set up a curated app list to preload like the local version (similarly we can group them by category)
        * Since not all apps are ready for workflows
      * Only load private app when user clicked and add 'more' button so we don't need to load all apps at one time
        * Actually they are loaded behind the scene and it won't block loading of other contents
  * Regarding fixed output filenames
    * How do we make SciApps not picky on fixed output names?
    * Is extended attribute helpful? http://www.linux-mag.com/id/8741/
    * A challenge to be handled on Agave level
  * Source of data (on the browsing panel)   
    * Change 'Browse DataStore' to 'Browse CyVerse Data Store'
    * Remove 'exampleData'
    * Change 'CyVerseUserData' to 'home'
    * Change 'CyVerseSharedData' to 'shared'
    * Change 'archivedJobs' to 'recentJobs'
    * Add page support? Ignore for now
  * Login optimization
    * Can we enable 'return' key'?
  * Other issues
    * Inputs can not be accessed from the diagram no matter its public or not, to be accessible
      * It has to be 'readable' by the world through Agave (do we want to do it? probably not)
      * It can not be a directory
    * User will be logged out after 4 hours
      * Can we renew the token in the backend?
      * Otherwise how do we save a long running workflow?