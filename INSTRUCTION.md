# Running the TodoList Application

To run the MySQL database with a persistent volume, first create a volume using `docker volume create mysql_data`. Then start the MySQL container with the volume attached by running `docker run -d --name mysql-container -v mysql_data:/var/lib/mysql -p 3306:3306 <your-dockerhub-username>/mysql-local:1.0.0`.

Next, check the IP address of the running MySQL container with `docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-container`. Make sure `'HOST'` in `todolist/settings.py` is set to that IP address (rebuild the app image if the IP changed), and run the application container connected to MySQL using `docker run -d --name todoapp-container -p 8000:8000 <your-dockerhub-username>/todoapp:2.0.0`.

The application image is available in my Docker Hub repository at https://hub.docker.com/r/albina2005/todoapp.

Once the application container is running, open http://localhost:8000 in your browser to access the application.