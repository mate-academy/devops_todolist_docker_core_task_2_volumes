# How to run Todoapp with MySQL

Replace `annasuprun` with your Docker Hub login before you push the images.

App image: https://hub.docker.com/r/annasuprun/todoapp

MySQL image: https://hub.docker.com/r/annasuprun/mysql-local

## 1. Build and run MySQL with a volume

From the project root:

```bash
docker build -f Dockerfile.mysql -t mysql-local:1.0.0 .

docker run -d \
  --name mysql-local \
  -p 3306:3306 \
  -v mysql_data:/var/lib/mysql \
  mysql-local:1.0.0
```

`-v mysql_data:/var/lib/mysql` keeps the database files in a Docker volume, so data stays after the container is removed.

Push the MySQL image to the `mysql-local` repository:

```bash
docker tag mysql-local:1.0.0 annasuprun/mysql-local:1.0.0
docker push annasuprun/mysql-local:1.0.0
```

## 2. Point the app at the running MySQL container

`docker build` of the app runs `python manage.py migrate`, so MySQL must already be up and `HOST` in `todolist/settings.py` must be the container IP, not `localhost`.

Wait until MySQL accepts connections, then read the IP:

```bash
docker inspect -f "{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}" mysql-local
```

Put that IP into `HOST` in `todolist/settings.py`:

```python
'HOST': '172.17.0.2',  # IP printed by docker inspect
```

## 3. Build and run the app container

```bash
docker build -t todoapp:2.0.0 .

docker run -d \
  --name todoapp \
  -p 8080:8080 \
  todoapp:2.0.0
```

The app container uses the MySQL IP saved in `settings.py` during the image build.

Push the app image:

```bash
docker tag todoapp:2.0.0 annasuprun/todoapp:2.0.0
docker push annasuprun/todoapp:2.0.0
```

## 4. Open the application in a browser

Wait until the app container logs show that the development server is running:

```bash
docker logs todoapp
```

Then open:

- Landing page: http://localhost:8080/
- API: http://localhost:8080/api/
