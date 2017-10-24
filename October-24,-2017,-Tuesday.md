* Optimizing the community version
  * No response when log in, need to wait for a while, then click on 'Login' multiple times
    * Is the reason that all apps (private and public) are pulling from Agave?
    * If true, we can modify it with following ways:
      * Set up a curated app list to preload like the local version (similarly we can group them by category)
        * Since not all apps are ready for workflows
      * Only load private app when user clicked and add 'more' button so we don't need to load all apps at one time
  * Regarding fixed output filenames
    * How do we make SciApps not picky on fixed output names?
    * Is extended attribute helpful? http://www.linux-mag.com/id/8741/
    * A challenge to be handled on Agave level
  * Source of data   