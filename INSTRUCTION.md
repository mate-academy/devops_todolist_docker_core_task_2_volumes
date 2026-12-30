# Instruction

## Docker Hub

Link to my personal Docker Hub repository with mysql-local image:

https://hub.docker.com/r/vladsur/mysql-local

Link to my personal Docker Hub repository with an app image:

https://hub.docker.com/r/vladsur/todoapp

## Requirements

Install Docker: https://www.docker.com/get-started/

## 1. Run the mysql-local image from Docker Hub

```bash
docker run -d -p 3306:3306 --name mysql -v my-mysql-data:/var/lib/mysql vladsur/mysql-local:1.0.0
```

## 2. Find IP address of the database container

```bash
docker network inspect bridge
```

In the `Containers` section, find the container named `mysql` and copy its
`IPv4Address` without the mask, e.g. `172.17.0.2/16` → `172.17.0.2`.

## 3. Run the todoapp image from Docker Hub

Replace `<DB_IP>` with the IP from step 2:

```bash
docker run -d -p 8080:8080 --name todoapp -e DB_HOST=<DB_IP> vladsur/todoapp:2.0.0
```

## 4. Access the application

Open in a browser: http://localhost:8080

## 5. Stop and remove the container

```bash
docker stop todoapp mysql
docker rm todoapp mysql
```
