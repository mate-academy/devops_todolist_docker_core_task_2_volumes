# Instructions

## Run MySQL container with volume

```bash
docker run -d \
  --name mysql-local \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  nazarroshchuk/mysql-local:1.0.0

## Run the App container which will connect to a MySQL db container
```bash
docker run -d -p 8080:8080 --name todoapp nazarroshchuk/todoapp:2.0.0

## Access the application
Open in browser: http://localhost:8080

Docker Hub
App image: https://hub.docker.com/r/nazarroshchuk/todoapp