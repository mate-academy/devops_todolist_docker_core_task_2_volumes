# Running the MySQL and Todo App containers

## 1. Build the MySQL image

```bash
docker build -f Dockerfile.mysql -t mysql-local:1.0.0 .
```

## 2. Start MySQL with persistent storage

Create a named volume, then start the database container. Without a `--network`
option, Docker connects it to the default `bridge` network:

```bash
docker volume create mysql-data
docker run -d \
  --name mysql-db \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  mysql-local:1.0.0
```

The volume keeps database files when the container is removed. Wait for MySQL
to finish starting before using the database:

```bash
docker logs -f mysql-db
```

## 3. Configure and build the app image

The app's database host is currently set in `todolist/settings.py`. Set `HOST`
to the IP address of the running MySQL container on Docker's default `bridge`
network. Find that address with:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-db
```

Update `HOST` in `todolist/settings.py` to the address returned, then build the
app image:

```bash
docker build -t todoapp:2.0.0 .
```

**Build-time migration note:** the app `Dockerfile` runs
`python manage.py migrate` while building the image. Therefore, the MySQL
database must be reachable from Docker's build process at the configured host
address. If the build reports a database connection error, this build-time
migration is the reason; the database being reachable from a running app
container alone is not sufficient.

## 4. Run the app container

Run the app without a `--network` option so it also uses the default `bridge`
network:

```bash
docker run -d \
  --name todoapp \
  -p 8080:8080 \
  todoapp:2.0.0
```

Open [http://localhost:8080](http://localhost:8080) in a browser. The API is at
[http://localhost:8080/api/](http://localhost:8080/api/).

## 5. Push the app image to Docker Hub

Create a Docker Hub repository named `todoapp`, sign in, tag the image with
your Docker Hub username, and push it:

```bash
docker login
docker tag todoapp:2.0.0 YOUR_DOCKERHUB_USERNAME/todoapp:2.0.0
docker push YOUR_DOCKERHUB_USERNAME/todoapp:2.0.0
```

Docker Hub repository: [YOUR_DOCKERHUB_USERNAME/todoapp](https://hub.docker.com/r/YOUR_DOCKERHUB_USERNAME/todoapp)

To push the MySQL image as well:

```bash
docker tag mysql-local:1.0.0 YOUR_DOCKERHUB_USERNAME/mysql-local:1.0.0
docker push YOUR_DOCKERHUB_USERNAME/mysql-local:1.0.0
```
