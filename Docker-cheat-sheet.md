* when powering up:
	- start machine - docker-machine start <machine name in virtualbox, or empty if default>
	- run the docker compose: docker-compose up -d

* run command in container: 
	- docker exec -it <id> <command>
	- bash: docker exec -it <id> /user/bash
	- mysql container: docker exec -it <mysql container id> mysql -uroot -p<pass>

* show container logs: 
	- docker logs <container id> [-f]"  optionally add the -f to follow the logs (ctrl+x to exit) 
	

* delete all containers:
docker rm -f $(docker ps -aq)

* delete all volumes:
docker volume rm $(docker volume ls -q --filter dangling=true)