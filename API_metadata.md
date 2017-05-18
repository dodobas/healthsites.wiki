# Healthsites API metadata

* we should expose metadata for our API calls
* metadata for example includes total number of pages
  * this can be used by the API consumers to simply 'prepare requests' when downloading data
* potential issues:
  * count(*) is a slow operation in PostgreSQL, sequential table scan on a dynamic set of user parameters
  * moving data window ... when using LIMIT/OFFSET it's a potentially slow operation - http://use-the-index-luke.com/sql/partial-results/fetch-next-page

# Thoughts on the API
* we probably want to implement a bulk download API, that will prepare data package (ZIP file) for the specified user request
* bulk data package preparation should be asynchronous 