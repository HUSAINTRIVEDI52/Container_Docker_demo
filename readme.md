To use docker as an ENVIROMENT and run the projects 
Run the below steps:

Clean up the whole system and delete every image container etc:

```
docker system prune -a
```

Build a docker file and creaete an image:
(execute the below command eother from the directory where dockerfile is present,or replace . with the path to dockerfile)

```
 docker build -t <tag_name> .
 ```

 Run a container from an image

 ```
 docker run -it --init -p <host_port>:<container_port> <image_name> 
 ```

 Bind mount project with docker container
 (Configure PWD according to your System)
 ```
 docker run -it --init -p 3002:3000 -v "${PWD}:/developer/nodejs/node-bind-mount-project" app-bind-mount-node:latest
 ```