Docker is the recommended method of running redball. The [provided Docker image](https://hub.docker.com/r/toddrob/redball) includes Python 3.7 and all required modules. 

Run the following command to pull the image from Docker Hub: 

`docker pull toddrob/redball`

Create directories on your server where logs and database files will be stored, so the files will exist outside the Docker containers. 

Then create a container, including mapped paths for logs and data. 

You don't need to change the port redball listens on. If you want to use a port other than the default 8087, just change the host port on the Docker container to the one forwarded through your router/firewall, and keep 8087 for the container port. The host and container ports to not need to be the same.