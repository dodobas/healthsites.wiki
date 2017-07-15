# Basic docker-compose for development

## Basic workflow

* basic configuration: `docker-compose.yml`
* overrides for the local development: `docker-compose.override.yml`
* (potential) production configuration: `docker-compose.prod.yml`

* these commands are equivalent: `docker-compose up` and `docker-compose -f docker-compose.yml -f docker-compose.override.yml up` 
* executing commands in production: `docker-compose -f docker-compose.yml -f docker-compose.prod.yml up`


## Rebuild and restart a service

* `docker-compose up -d --no-deps --build <service_name>`


## Swarm basics

* create a network
  * `docker network create test_net --driver overlay --attachable`
* create a service, initially with 3 replicas, on the test_net network with DNS RR discovery
  * `docker service create --name my_service --replicas 3 --network test_net --endpoint-mode dnsrr jwilder/whoami`
* scale a service
  * `docker service scale my_service=10`
* restart a service
  * `docker service update my_service --force`
  

## Docker image management

* login to the hub/repository service
  * `docker login`
* build an image
  * `docker build django_project/ -t healthsites/web`
* push an image to the hub/repository
  * `docker push healthsites/web`
* (option) tag image with a specific version
  * `docker tag healthsites/web:latest healthsites/web:2017.07.1`
  * `docker push healthsites/web:2017.07.1`


## Deploy 'stack' of services defined in the docker-compose file

* deploy the stack
  * `docker stack deploy -c docker-compose.prod.yml hs`
* stack and swarm only work with images from a repository, after building an image we must push the image to the repository
* to update a service with a new image
  * `docker service update --image healthsites/nginx:latest --force hs_nginx`


## Secret management in Swarm

* create secrets
  * `docker secret create my_secret some_file/text`
* then we map secrets in the docker-compose configuration file with services
