
* **App Image:** [https://hub.docker.com/r/todoroff0079/todoapp](https://hub.docker.com/r/todoroff0079/todoapp)
* **MySQL Image:** [https://hub.docker.com/r/todoroff0079/mysql-local](https://hub.docker.com/r/todoroff0079/mysql-local)


To ensure your database data persists even if the container is deleted, create a Docker volume:
```bash
docker volume create mysql_data
