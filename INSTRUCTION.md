# Application Setup & Run Instructions

## Docker Hub Repository

Application:
https://hub.docker.com/r/gregoryu85/todoapp

MySQL:
https://hub.docker.com/r/gregoryu85/mysql-local

## 1. Run MySQL Container with Volume Attached

1. Create a Docker volume to persist database data:

```
docker volume create mysql_data
```

2. Run the MySQL container in detached mode with the volume attached:

```
docker run -d \
    --name mysql-db \
    -v mysql_data:/var/lib/mysql \
    mysql-local:1.0.0
```

3. Get the internal IP address of the running MYSql container. Take the address from object with key "Containers":

```
docker network inspect bridge
```

## 2. Run the Application Container

1. Make sure the MySQL container (`mysql-db`) is running and the application database configuration points to its IP address.

2. Build the application image

```
docker build -t todoapp:2.0.0 .
```

3. Run the application container and map the host port to the container port:

```
docker run -d \
    --name todoapp \
    -p 8080:8000 \
    todoapp:2.0.0
```

## 3. Access the Application via Browser

1. Browse the API:

```
http://localhost:8080/api/
```

2. Start on the landing page:

```
http://localhost:8080/
```
