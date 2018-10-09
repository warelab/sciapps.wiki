* Updated genome service for RSEM_quant
  * Bug in reloading jobs: old jobs without using staged index are reloaded with staged index
  * The reason is that staged index is used for rerunning one of the jobs
  * Seems to be a bug with enum parameters only
* Traveling to SF this week for TERRA-ref