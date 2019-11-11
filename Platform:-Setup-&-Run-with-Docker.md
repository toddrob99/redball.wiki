Docker is the recommended method of running redball. The [provided Docker image](https://hub.docker.com/r/toddrob/redball) includes Python 3.7 and all required modules. 

Run the following command to pull the image from Docker Hub: 

`docker pull toddrob/redball:latest`

Create directories on your server where logs and database files will be stored, so the files will exist outside the Docker containers. For example let's say you created c:\users\yourusername\redball\db and c:\users\yourusername\redball\logs. 

Then create a container, including mapped paths for /app/logs and /app/data as well as a TZ environment variable with your timezone name (e.g. America/New_York).

```
docker create \
  --name=redball \
  -v c:/users/yourusername/redball/db:/app/data \
  -v c:/users/yourusername/redball/logs:/app/logs \
  -e TZ=America/New_York \
  -p 8087:8087 \
  toddrob/redball:latest
````

Note: You do not need to change the port redball listens on. If you want to use a port other than the default 8087, just change the host port on the Docker container to the one forwarded through your router/firewall, and keep 8087 for the container port. The host and container ports to not need to be the same. For example, if you want to use port 12345, include `-p 12345:8087` in the above command instead of `-p 8087:8087`. If you do change the port in redball settings or you want to forward the SSL port instead, update the docker command with the applicable host and container ports.