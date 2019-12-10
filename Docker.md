<center><img src="http://blog.phusion.nl/wp-content/uploads/2013/11/docker.png" width="233" height="196" alt="Docker"></center>  

## Docker Doc
[Docker](https://docs.docker.com/get-started)

## Install Docker
[Ubuntu](https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-16-04-es)
[Mac](https://download.docker.com/mac/stable/Docker.dmg)
[Windows](https://download.docker.com/win/stable/InstallDocker.msi)  


## Useful commands  
* **Build image** *  
`docker build -t your_image_name dir_of_your_dockerfile` 
* **Run container with volume** *  
`docker run -v your_data_volume:/shared -it -p 3000:3000 your_project_container`  
* **Stop all running containers**  
`docker stop $(docker ps -a -q)`  
* **Remove all stopped containers**  
`docker rm $(docker ps -a -q)`  
* **Remove all images**  
`docker rmi $(docker images -a -q)`  
* **Remove all existing containers**  
`docker rm $(docker ps -a -f status=exited -q)`  
* **Remove dangling volumes**  
`docker volume rm $(docker volume ls -f dangling=true -q)`  
* **Prune unsued stuffs**  
`docker system prune -a --volumes` 
* **Check Docker Container IP**  
`docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name_or_id`
* **Copy file from docker container to host**  
`docker cp <containerId>:/file/path/within/container /host/path/target`        
* **Load database dump (with dump.sql available in your project root path)**        
`docker exec -i your_postgres_container psql -U postgres your_project_container < dump.sql`  
* **Open psql terminal**  
`docker exec -it your_postgres_container psql -U postgres your_project_container`     