* App Image: [https://hub.docker.com/r/todoroff0079/todoapp](https://hub.docker.com/r/todoroff0079/todoapp)
* MySQL Image: [https://hub.docker.com/r/todoroff0079/mysql-local](https://hub.docker.com/r/todoroff0079/mysql-local)


1. **Create a volume** to persist MySQL data:
   ```bash
   docker volume create mysql_data
