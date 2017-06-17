# Social users app

* users can authenticate with 3rd party auth providers

## Potential problems

* there are multiple One2One fields which reference a User model
  * these need to be consolidated in a custom user model
* python-social-auth module is out of date
  * we need to update the python-social-auth module
  * new python-social-auth is modularized, there might be some migration issues
* connecting 3rd party auth providers is not working
  * there is a `/profile` page which should allow users to connect different auth providers
  * after successfull auth with OSM, while trying to connect with my user which is logged in using Twitter, nothing changed (no records were added to the database)


## Ideas

* healthsites should be more user centric
* we need to make user 'govern' his events
  * events: data changes, watches, profile
* OpenStreetMap Login is required to change the data on the OSM
  * how do we handle edits by users which don't have an OSM account (do we use a healthsites Proxy user?) 
