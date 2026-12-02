# ToDo app: Docker instructions

The app runs in two containers: a MySQL database and the Django app. Start the database first, because the app image runs migrations at build time.

Docker Hub repositories:

- MySQL image: https://hub.docker.com/r/mykolams9/mysql-local (`mykolams9/mysql-local:1.0.0`)
- App image: https://hub.docker.com/r/mykolams9/todoapp (`mykolams9/todoapp:2.0.0`)

## 1. Build the MySQL image

From the repository root (where `Dockerfile.mysql` is):

```bash
docker build -f Dockerfile.mysql -t mysql-local:1.0.0 .
```

The image creates the database `app_db` and the user `app_user` with password `1234` (set with `ENV` in `Dockerfile.mysql`).

## 2. Run the MySQL container with a volume

A named volume keeps the database data after the container is removed:

```bash
docker volume create mysql-data

docker run -d --name mysql-db \
    -v mysql-data:/var/lib/mysql \
    mysql-local:1.0.0
```

Check that the database is ready. The log prints `ready for connections` twice on the first start: once for the temporary server during setup, and once for the real server. Wait for the second one, with `port: 3306`:

```bash
docker logs mysql-db
```

## 3. Get the IP address of the MySQL container

The app connects to MySQL by IP address:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-db
```

Put this IP in `todolist/settings.py` as the `HOST` value of `DATABASES`:

```python
'HOST': '172.17.0.2',  # Replace with the IP from the command above
```

If the MySQL container is restarted, its IP may change. Check the IP again and rebuild the app image.

## 4. Build the app image

Build the app only after the MySQL container is running and `HOST` is set, because the build runs `python manage.py migrate` against that database:

```bash
docker build -t todoapp:2.0.0 .
```

## 5. Run the app container

```bash
docker run -d --name todoapp -p 8080:8080 todoapp:2.0.0
```

The container connects to the MySQL container through the IP in `HOST`.

The published image `mykolams9/todoapp:2.0.0` has `HOST` set to `172.17.0.2` at build time. It connects only if the MySQL container has that IP. Check it with the command from step 3. If the IP is different, build your own image after setting `HOST` (steps 3 and 4) and use `todoapp:2.0.0` from step 5.

To run the published image, make sure the MySQL container has IP `172.17.0.2`:

```bash
docker run -d --name todoapp -p 8080:8080 mykolams9/todoapp:2.0.0
```

The container runs the Django development server on port `8080`. `-p 8080:8080` publishes it on the same port of your machine.

## 6. Open the app in a browser

Go to http://localhost:8080

The API is at http://localhost:8080/api/

## 7. Stop and remove the containers

```bash
docker stop todoapp mysql-db
docker rm todoapp mysql-db
```

The data stays in the `mysql-data` volume. Remove it only if you want to erase the database:

```bash
docker volume rm mysql-data
```

## Push the images to Docker Hub (for maintainers)

```bash
docker login

docker tag mysql-local:1.0.0 mykolams9/mysql-local:1.0.0
docker push mykolams9/mysql-local:1.0.0

docker tag todoapp:2.0.0 mykolams9/todoapp:2.0.0
docker push mykolams9/todoapp:2.0.0
```
