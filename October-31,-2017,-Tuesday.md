* Bugs
  * Metadata didn't show up for the Annotation workflow
    * Resolved by fixing system from data.sciapps.org to sciapps.org
    * Also rebuild view to display more metadata
  * PCA app can't display three defined outputs although app has been updated
    * Need to clean out browser cache and hard reload
  * Community version failed to load app form occasionally and need to refresh multiple times
    * Could we set up preload apps as the public version?
* Improvements
  * Load workflow
    * Make it a page? 
    * Give the option of taking a url like inputs?
  * My workflow
    * Done: Use favicon for actions?
    * Add total workflows count and max 20 per page?
  * Public workflow
    * Convert to page like 'My workflow' but without 'Edit' or 'Delete'
    * Move text to 'Help', also add platform guide to help, contrary to current 'Quick Start'
  * Diagram
    * popup works with mermaid?
    * tooltip is supported: https://mermaidjs.github.io/flowchart.html
    * Download:  https://mermaidjs.github.io/mermaid-live-editor/
  * Job page, necessary? How to distinguish them? With Agave job id?
    * Can we add 'My jobs' page?
    * List all jobs, allow delete and load
    * 'Load' will make the job appear in the right column for building new workflows 
  * Frontpage
    * Increase image size with screen size? Or fix width?
 
