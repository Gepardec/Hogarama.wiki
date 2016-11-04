This page describes the different docker images and their configuration.

The central docker image is jwilder/nginx-proxy. It is a reverse proxy to route http(s) requests to other containers.

## jwilder/nginx-proxy
Documentation can be found [here](https://github.com/jwilder/nginx-proxy).
To start this container:
sudo docker run --name nginx-proxy -d -p 80:80 -p 443:443 --restart=always -v /home/ec2-user/Docker/NginxProxy:/etc/nginx/certs -v /var/run/docker.sock:/tmp/docker.sock:ro --security-opt=label:type:docker_t  jwilder/nginx-proxy 

### -p 80:80 -p 443:443
Port 80 and 443 is exported.

### /home/ec2-user/Docker/NginxProxy
Is where the certificates are for https

### /var/run/docker.sock
This docker container recognises when an other container is started. It checks if a environment variable VIRTUAL_HOST is set for the other container.
