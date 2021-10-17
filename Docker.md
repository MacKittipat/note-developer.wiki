## Commands 

**Run Container**
```
docker run ARGS HOST_PORT:CONTAINER_PORT IMAGE_NAME
docker run -d -p 80:80 docker/getting-started
```
* `-d` : Run in background

**Build Container**
```
docker build ARG PATH_TO_DOCKERFILE
docker build -t getting-started .
```
* `-t` : Tag name