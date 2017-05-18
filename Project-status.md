# Repository and code

## Branches

### Current situation

* new development branch **develop**
* release branch **master**

* **osm-import** - there are some changes, not sure if we can merge/remove it

* **cache_clusters** - remove
* **revert-574-develop** - looks like we can remove it
* **gh-pages** - simple generic documentation - I would remove it 

### Ideas

* use **master** as the main branch
* use *feature branches* or *forked repositories* as development branches
* use tags to mark the release (tags)

* http://endoflineblog.com/oneflow-a-git-branching-model-and-workflow

## Tags

### Current situation

* used to mark releases
* release notes are not used
* naming scheme `version-1_9_5` - is not standard and too verbose

### Ideas

* remove current tags based on http://semver.org/
  * semantic versioning is not applicable for web services, end users don't really care what version are they accessing, as long as it works for them
  * a lot of supporting packages don't follow the true semver principles, there are braking changes introduced by micro version updates
* use versioning based on http://calver.org/
  * YY.0M.MICRO - 17.05.4 - 4th release in May, 2017
  * this might imply that we have monthly release cycle but at the moment that is not planned

## Code/Documentation

### Current situation

* code and documentation are not in sync, so it's difficult to get started
  * documentation references scripts and directories which do not exist
* code is lacking automated tests
  * code is becoming complex and hard to test because it's not written with automated test mindset
  * new features have been added without automated tests, and broke previous automated test suite
* there are a lot of inter dependencies so it might be difficult to write tests without refactoring
* code is written for Python2
* supporting (3rd party) modules have not been upgraded
* using rabbitmq for very simple asynchronous tasks
* simple coding conventions have not been applied - code style is all over the place
* code in Django templates is not 'simple'
* deployment directory is 'not maintained'
* OnBoarding new developers is not easy
  * we are advertising to use Docker for development but it's not clear how to set everything up
* code in views is too complex, there is a mix of class based views and functional views

### Ideas

* get a working automated test suite and enforce basic coding conventions (anything that can be automated)
* improve test coverage
  * this will enable us to have more confidence when adding new features
  * we can easily upgrade to Python3
* simplify Django templates
* discuss if we really need to use rabbitmq for simple asynchronous tasks
* update documentation to reflect changes in the code
* add alternative guides for setting up a development environment

## Wiki/Documentation

### Current situation

* documents in the wiki are our only documentation

### Ideas

* use GitHub Pages project to create a Project site focused on providing useful information to developers and anyone who wants to consume our API
  * we can probably setup a docs.healthsites.io domain
* move stable documentation to a GitHub Pages project
  * use Wiki for 'work in progress' documents

# Infrastructure

## Servers

* there are two servers (Hetzner) - staging and production
  * waiting for access
* who is responsible for deployment
  * documentation is not clear on how to deploy and manage the service
* who is responsible for server maintenance/upgrades  

## Domains

* we have `healthsites.io` domain
  * who is responsible for managing the domain


# Development workflow

## Current situation

* issues are labeled and sometimes grouped by specific milestones
* milestones are then used to filter issues on the waffle.io board
* waffle.io board is used as an overview of the current effort and issue status
* it's not clear what is currently actively developed and what are features that we should develop
  * what are the features with the highest value

## Ideas

* instead of the waffle.io use GitHub Projects - Kanban style issue overview
  * a project is a set of features, and one feature can be in multiple projects
* milestones are used to group features
  * examples of milestones: Full Data Lifecycle, Code Cleanup, HDX Integration, ...
* labels are used to organize issues and provide more contextual information
