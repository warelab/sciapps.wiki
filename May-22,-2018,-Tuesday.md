* The visualization favicon is added and a play icon will be shown next to the output files that end with .plot or .html
  * We could initiate the copy of output file automatically and display the play icon for those files
    * Will this be a burden for CSHL server?
  * We need to add support for bam, etc though files will not be copied
* For bugs related to the truncated methylation workflow diagram
  * An easy fix is to change viewbox from [0 0 1345 522] to [0 -30 1345 552]
  * Not sure how to change the mermaid code