* Building workflow is slow
  * Calls Agave files-list, can be replaced by taking outputs from local App json
  * Calls Agave jobs-list if job is not in Database (rare only if rebuild database)
  * Fixed
* Duplicated history
  * Not sure why
  * Might be fixed by above changes
  * Fixed