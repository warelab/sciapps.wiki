* Metadata
  * Need to encode metadata beforehand, is this fixable?
  * Can't handle special characters, is this fixable?
* Discussion with Andrew
  * Hackathon during Biology of Genomes, May 7 - 11
  * Use a graphical database to chain data together
  * Given a workflow id, call SciApps API to retrieve metadata, jobId, inputs, outputs, parameters, browser track signal
  * Chain other metadata, e. g. organism (from parameter index), sample, publication, tutorial, etc
  * Add CMS page as a node to the graphical database 
  * Graphical database --> BRapi --> Visualization