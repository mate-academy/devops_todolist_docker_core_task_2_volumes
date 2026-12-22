# Django ToDo List + MySQL: Docker Instructions
 
## Docker Hub
 
- App image: https://hub.docker.com/r/davydoff21/todoapp (`davydoff21/todoapp:2.0.0`)
- MySQL image: https://hub.docker.com/r/davydoff21/mysql-local (`davydoff21/mysql-local:1.0.0`)
 
## 1. Build and run the MySQL container (with a volume)
 
`Dockerfile.mysql` is based on the official MySQL image and sets `ENV` variables that create the `app_db` database and the `app_user` user (password `1234`).
 
Build the image:
 
```bash
docker build -f Dockerfile.mysql -t mysql-local:1.0.0 .
```
 
Run the container with the volume `my-mysql-data` attached (the data is kept even if the container is removed):
 
```bash
docker run -d -p 3307:3306 --name my-mysql -v my-mysql-data:/var/lib/mysql mysql-local:1.0.0
```
 
> Port `3307` is used on the host because `3306` can be already taken by a local MySQL.
 
Or use the image from Docker Hub:
 
```bash
docker run -d -p 3307:3306 --name my-mysql -v my-mysql-data:/var/lib/mysql davydoff21/mysql-local:1.0.0
```
 
## 2. Find the IP address of the MySQL container
 
```bash
docker network inspect bridge
```
 
Find `my-mysql` in the `Containers` section and copy its `IPv4Address` (for example `172.17.0.3`, without `/16`).
 
## 3. Set the MySQL IP in the app
 
In `todolist/settings.py` put this IP into `HOST`:
 
```python
DATABASES = {
    'default': {
        'ENGINE': 'mysql.connector.django',
        'NAME': 'app_db',
        'USER': 'app_user',
        'PASSWORD': '1234',
        'HOST': '172.17.0.3',   # IP of the my-mysql container
        'PORT': '',
    }
}
```
 
> The MySQL container must be **running** before you build the app image, because the migration (`RUN python manage.py migrate`) is executed during the build.
 
## 4. Build and run the app container
 
```bash
docker build -t todoapp:2.0.0 .
docker run -d -p 8080:8080 --name todoapp todoapp:2.0.0
```
 
Or use the image from Docker Hub:
 
```bash
docker run -d -p 8080:8080 --name todoapp davydoff21/todoapp:2.0.0
```
 
If the name `todoapp` is already in use, remove the old container first: `docker rm -f todoapp`.
 
Check that the app started:
 
```bash
docker logs todoapp
```
 
You should see `Starting development server at http://0.0.0.0:8080/`.
 
## 5. Open the app in a browser
 
- App: http://localhost:8080/
- API: http://localhost:8080/api/
 
## Stop and clean up
 
```bash
docker stop todoapp my-mysql
docker rm todoapp my-mysql
```
 
The volume `my-mysql-data` is not removed with the containers. To delete it too: `docker volume rm my-mysql-data`.