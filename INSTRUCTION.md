# Instructions

## 1. Create a shared Docker network

```bash
docker network create todoapp-network
```

## 2. Run MySQL container with volume

```bash
docker run -d \
  --name mysql-local \
  --network todoapp-network \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  nazarroshchuk/mysql-local:1.0.0
```

Wait 10-15 seconds for MySQL to initialize, then verify:

```bash
docker logs mysql-local
```

## 3. Get the MySQL container IP address

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-local
```

## 4. Run the App container

Replace `<MYSQL_IP>` with the IP from step 3:

```bash
docker run -d \
  --name todoapp \
  --network todoapp-network \
  -p 8080:8080 \
  -e MYSQL_HOST=<MYSQL_IP> \
  nazarroshchuk/todoapp:2.0.0
```

## 5. Access the application

Open in browser: http://localhost:8080

## Docker Hub

App image: https://hub.docker.com/r/nazarroshchuk/todoapp
