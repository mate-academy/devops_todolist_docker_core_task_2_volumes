# Docker Todo Application — Instructions

## Prerequisites

- Docker Desktop installed and running.
- Access to Docker Hub.

## 1. Create Docker Network

Create a Docker network for communication between MySQL and the Django application:

```bash
docker network create --subnet=172.20.0.0/16 todo-network
```

If the network already exists, skip this command.

## 2. Start MySQL Container

Pull the MySQL image from Docker Hub:

```bash
docker pull anastasiiabudko/mysql-local:1.0.0
```

Create a named volume for persistent MySQL data:

```bash
docker volume create mysql-data
```

Run the MySQL container:

```bash
docker run -d \
  --name mysql-local \
  --network todo-network \
  --ip 172.20.0.2 \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  anastasiiabudko/mysql-local:1.0.0
```

Wait until MySQL is ready:

```bash
docker logs -f mysql-local
```

The database configuration:

- Database: `app_db`
- Username: `app_user`
- Password: `1234`
- Port: `3306`

## 3. Start Django Application

Pull the application image:

```bash
docker pull anastasiiabudko/todoapp:2.0.0
```

Run the application container:

```bash
docker run -d \
  --name todoapp \
  --network todo-network \
  -p 8080:8080 \
  anastasiiabudko/todoapp:2.0.0
```

Apply database migrations:

```bash
docker exec -it todoapp python manage.py migrate
```

## 4. Access the Application

Open the following URL in your browser:

http://localhost:8080

The Django application will be available on port `8080`.

## 5. Docker Hub Repositories

- MySQL image: https://hub.docker.com/r/anastasiiabudko/mysql-local
- Todo application image: https://hub.docker.com/r/anastasiiabudko/todoapp

## 6. Stop Containers

To stop the containers:

```bash
docker stop todoapp mysql-local
```