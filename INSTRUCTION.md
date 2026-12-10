# ToDo app with MySQL in Docker

## Docker Hub

- App image: https://hub.docker.com/r/arturchiknt/todoapp
- MySQL image: https://hub.docker.com/r/arturchiknt/mysql-local

## 1. Run MySQL with a volume

```
docker volume create mysql_data
docker run -d --name mysql-db -v mysql_data:/var/lib/mysql arturchiknt/mysql-local:1.0.0
```

Wait until the logs show "ready for connections":

```
docker logs mysql-db
```

Find the container IP address:

```
docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" mysql-db
```

## 2. Run the app container

Set the IP address from the previous step as `HOST` in `DATABASES` in `todolist/settings.py`, then build and run the app:

```
docker build -t todoapp:2.0.0 .
docker run -d --name todoapp -p 8080:8080 todoapp:2.0.0
```

Or use the ready image from Docker Hub:

```
docker pull arturchiknt/todoapp:2.0.0
docker run -d --name todoapp -p 8080:8080 arturchiknt/todoapp:2.0.0
```

## 3. Access the application

Open http://localhost:8080 in your browser.
The API is available at http://localhost:8080/api/.
