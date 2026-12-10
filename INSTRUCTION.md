# ToDo app with MySQL in Docker

## Docker Hub

- App image: https://hub.docker.com/r/arturchiknt/todoapp
- MySQL image: https://hub.docker.com/r/arturchiknt/mysql-local

## 1. Run MySQL with a volume

```
docker volume create mysql_data
docker run -d --name mysql-db -v mysql_data:/var/lib/mysql arturchiknt/mysql-local:1.0.0
```

Wait until the logs show "ready for connections" with port 3306:

```
docker logs mysql-db
```

Find the IP address of the MySQL container:

```
docker inspect -f "{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}" mysql-db
```

## 2. Configure and run the app container

The database host is set at build time, so the app image must be built after setting the correct IP.

1. Open `todolist/settings.py` and set the IP address from the previous step as `HOST` in `DATABASES`:

```
'HOST': '<MYSQL_CONTAINER_IP>',
```

2. Build the image and run the container:

```
docker build -t todoapp:2.0.0 .
docker run -d --name todoapp -p 8080:8080 todoapp:2.0.0
```

3. Check that the app has started:

```
docker logs todoapp
```

The image on Docker Hub was built with the host `172.17.0.2`, so it should not be used directly unless your MySQL container has exactly this IP address. Build the image yourself as described above.

## 3. Access the application

Open http://localhost:8080 in your browser.
The API is available at http://localhost:8080/api/.
