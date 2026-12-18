# Run Django ToDo with MySQL

## Docker Hub images

- [Django app — todoapp:2.0.0](https://hub.docker.com/r/anthony047/todoapp/tags)
- [MySQL — mysql-local:1.0.0](https://hub.docker.com/r/anthony047/mysql-local/tags)

## Run the MySQL

```bash
docker run -d --name todo-mysql --network bridge \
  -v todo-mysql-data:/var/lib/mysql \
  anthony047/mysql-local:1.0.0

docker logs --tail 30 todo-mysql
```

Wait for `ready for connections` on port `3306`. The named volume
`todo-mysql-data` stores the database files across container replacements.

## Run the Django app

1. Leave `todo-mysql` running. Run `docker inspect todo-mysql` and find its
   `IPAddress` under `NetworkSettings → Networks → bridge`.
2. In `todolist/settings.py`, set the database `HOST` to that IP address.
3. With MySQL ready, build the Django image from the project folder. During
   the build, the Dockerfile runs `python manage.py migrate` to create the
   required tables in MySQL. `--no-cache` makes sure this step runs even
   when Docker has a cached build and you're using a fresh MySQL volume.

   ```bash
   docker build --no-cache -t todoapp:2.0.0 .
   ```

   After the build succeeds, start the app:

   ```bash
   docker run -d --name todoapp-volumes --network bridge -p 8081:8080 todoapp:2.0.0
   ```
4. Open [http://localhost:8081/](http://localhost:8081/) in your browser.