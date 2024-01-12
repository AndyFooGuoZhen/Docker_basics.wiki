# Docker compose 
Docker Compose is a tool that allows you to define and manage multi-container Docker applications. It provides a simple way to define the services, networks, and volumes required for your application in a declarative YAML file.

### Guide for using docker-compose for projects with multiple services
Link : https://www.honeybadger.io/blog/docker-django-react/

### Building and running multiple containers from Dockerfile
```
docker-compose up
```
### Sample Docker Compose file

```
services:
  frontend:                        #Define services here
  build: ./aws_tutorial            #Specify dockerfile location
    ports:
     - "3000:3000"
    volumes:                       #Maps host volume to container volume
     - ./aws_tutorial:/frontend
  backend:
    build: ./Backend
    environment:
      - SECRET_VARAIABLE=SECERET_VALUE
    ports:
      - "8000:8000"
    volumes:
      - ./Backend:/backend

```

Specifics on volumes : Mapping of host and container volume allows changes to sync between files in host machine and container. EX : if new code is added onto host machine, new code files will be added into container as well. EX: If volume is specified as /frontend:/frontendContainer and frontendContainer is not set as WORKDIR in Dockerfile, a new directory named frontendContainer will be created in the container.

### Tips when building CICD pipeline via Jenkins
Hide console outputs from docker-compose up by doing 

```
docker-compose up -d
```