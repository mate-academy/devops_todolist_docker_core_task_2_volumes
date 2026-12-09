# ToDo App with MySQL

## Docker Hub Images

- MySQL: https://hub.docker.com/r/ilnech/mysql-local
- ToDo App: https://hub.docker.com/r/ilnech/todoapp

## Requirements

- Docker installed and running

## 1. Build the MySQL image

```bash
docker build . -f Dockerfile.mysql -t mysql-local:1.0.0
```

## 2. Create a Docker volume
git status
```bash
docker volume create my-mysql-data
```

## 3. Run the MySQL container

```bash
docker run -d -p 3306:3306 --name my-mysql -v my-mysql-data:/var/lib/mysql mysql-local:1.0.0
```

Check that MySQL is ready:

```bash
docker logs my-mysql
```

## 4. Configure the database connection

Find the MySQL container IP address:

```bash
docker network inspect bridge
```

Update the database HOST in `todolist/settings.py`
with the MySQL container IP address.

## 5. Build the ToDo application image

```bash
docker build . -t todoapp:2.0.0
```
## Initialize the database schema

Make sure the MySQL container is running and ready
to accept connections.

Run the database migrations:

```bash
docker run --rm --entrypoint python todoapp:2.0.0 manage.py migrate
```

This creates the required database tables before
starting the application.

## 6. Run the application container
The Django server is explicitly configured in the
Dockerfile to listen on 0.0.0.0:8080 instead of
the default port 8000.

```bash
docker run -d --name todoapp-v2 -p 8080:8080 todoapp:2.0.0
```

## 7. Access the application

Open your browser:

- Application: http://localhost:8080/
- API: http://localhost:8080/api/

## 8. Check running containers

```bash
docker ps
```

## 9. Stop the containers

```bash
docker stop todoapp-v2 my-mysql
```

## 10. Restart the containers

```bash
docker start my-mysql
```

Wait until MySQL is ready for connections.

```bash
docker start todoapp-v2
```

Database data is stored in the `my-mysql-data` volume
and persists after container removal.