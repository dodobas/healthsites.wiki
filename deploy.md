# Deployment procedure

1. install docker
1. install docker-compose
1. on deployment folder, there is 71-apt-cacher-ng.template. copy and paste in same path but without .template
1. on deployment folder, execute `make deploy`


## The process
* `cd /home/web/healthsites/`
* `cd deployment`
* git fetch/checkout
* `make deploy`

## Research
* wtf is hcid-watchkeeper?
* local changes ?
* let's encrypt setup ?
  * what packages are we using
* staging deployment has local changes ... which had to be commented out

# Development procedure

1. execute make devweb
1. on pycharm setting -> project interpreter -> click 'cogs' icon -> add remote
1. fill localhost=localhost, port=49363, username=root, password=docker, python interpreter path=/usr/local/bin/python
1. setting -> language&framework -> django -> enable django support -> set django project root to path for healtsites/django_project
1. run -> edit configurations -> add 'django-server' -> fill host=0.0.0.0, port=8080, select python interpreter as our project interpreter