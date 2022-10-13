Welcome to the Docker_tutorials- wiki!

Docker commands:
* ps – list running containers.
`syntax: docker ps`
  * ps -a – list all running & not running containers.
syntax: docker ps -a
  * ps -q – display only containers Ids.
syntax: docker ps -q

* pull – downloads container, but does not start.
syntax: docker pull containers-name.

* run – start a container.
syntax: docker run containers-name.

* run -d – runs a container in the background and brings your prompt back to the terminal.

syntax: docker run -d containers-name

* run -it – brings prompt inside a container.
syntax: docker run -it container-name command
example:
docker run -it centos bash
output: root@centos #

* stop – to stop a container.
syntax: docker stop container-name

* rm – remove a container.
syntax: docker rm container-name
example: remove all containers (non running)
$ docker rm $(docker ps -aq)

* images – list images.
syntax: docker images

* rmi – remove images. Containers have to be first stopped before being removed.
syntax: docker rmi container-name
syntax: docker rmi container-name-1st-2-letters

* append – add command end of docker container.
syntax: docker run container-name command
example: docker run ubuntu sleep 5
Will run container for 5 seconds, with out “sleep 5” would exit right away.

* exec – execute a command inside the container.
syntax: docker exec container-ID command
example: docker exec centos cat /etc/release