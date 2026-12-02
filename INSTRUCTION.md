## Run MySQL container with volume:
```bash
docker build . -f Dockerfile.mysql -t mysql-local:1.0.0
docker run -d -p 3306:3306 --name mysql -v mysql-local-data:/var/lib/mysql mysql-local:1.0.0
```
## Run the App container:
Find the mysql container IP and set it as HOST in todolist/settings.py:
```bash 
docker network inspect bridge
docker build . -t todoapp:2.0.0
docker run -d -p 8080:8080 --name todoapp todoapp:2.0.0
The Dockerfile ENTRYPOINT runs Django on 0.0.0.0:8080, so the port mapping is 8080:8080
```
## Docker Hub:
https://hub.docker.com/r/memilkish/todoapp
 ## Access the app in browser: 
 http://localhost:8080