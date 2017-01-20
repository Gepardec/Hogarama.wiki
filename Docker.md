This page describes the different docker images and their configuration.

The central docker image is jwilder/nginx-proxy. It is a reverse proxy to route http(s) requests to other containers.

## jwilder/nginx-proxy
Documentation can be found [here](https://github.com/jwilder/nginx-proxy).

### To start this container:
docker run --name nginx-proxy -d -p 80:80 -p 443:443 --restart=always -v /data/sandbox/Docker/NginxProxy/vhost.d:/etc/nginx/vhost.d:ro -v /data/sandbox/Docker/NginxProxy/certs:/etc/nginx/certs:ro -v /var/run/docker.sock:/tmp/docker.sock:ro --security-opt=label:type:docker_t jwilder/nginx-proxy

### -p 80:80 -p 443:443
Port 80 and 443 is exported.

### -v /data/sandbox/Docker/NginxProxy/certs:/etc/nginx/certs:ro
Mounts certificates in /data/sandbox/Docker/NginxProxy/certs to /etc/nginx/certs in the container with read-only.

### -v /var/run/docker.sock:/tmp/docker.sock:ro
This docker container recognises when an other container is started. It checks if a environment variable VIRTUAL_HOST is set for the other container.
To view which containers are recognized by nginx: 
sudo docker exec -it nginx-proxy cat /etc/nginx/conf.d/default.conf

### --security-opt=label:type:docker_t
Is for selinux security. Without it docker does not have the permission for the connected folders

## sonatype/nexus3
This container is our nexus3. Documentation can be found [here](https://hub.docker.com/r/sonatype/nexus3/).

Because of a problem with nginx-proxy the endpoint for nexus is:
http://hogarama.gepardec.at:8081/
Not really secure so this has to be FIXED!

To connect the docker client to the repository type:
docker login dockerrep.hogarama.gepardec.at
Most likely you will get an error because you have to add the certificate on your computer.
Download the certificate from AWS /data/sandbox/Docker/NginxProxy/certs
Have a look [here](https://docs.docker.com/registry/insecure/#docker-still-complains-about-the-certificate-when-using-authentication)

After that restart the docker deamon and you are good to go.


### To start this container:
docker run -d --name nexus --restart=always -p 8081:8081 -p 8082:8082 -e VIRTUAL_HOST=dockerrep.hogarama.gepardec.at -e VIRTUAL_PORT=8082 -v /data/nexus/nexus-data/:/nexus-data --security-opt=label:type:docker_t sonatype/nexus3

### -e VIRTUAL_HOST=dockerrep.hogarama.gepardec.at -e VIRTUAL_PORT=8081
docker client can push to https://dockerrep.hogarama.gepardec.at

### -v /data/nexus/nexus-data/:/nexus-data
/data/nexus/nexus-data/ is the attached volume in aws. For documentation see [here](https://sites.google.com/a/gepardec.com/internal/hogarama).
/nexus-data is the mapped folder in the container.

### --security-opt=label:type:docker_t
selinux security issue.

---------------------------------------------------------------------------------
## Jenkins(dockerrep.hogarama.gepardec.at/jenkins-hogarama)
To start jenkins on AWS:
```
docker run -d --name jenkins --restart=always --privileged -p 8180:8080 -e VIRTUAL_HOST=jenkins.hogarama.gepardec.at -e VIRTUAL_PORT=8180 -v /data/jenkins/ciwork:/var/lib/jenkins --security-opt=label:type:docker_t dockerrep.hogarama.gepardec.at/jenkins-hogarama
```

Jenkins is up on:
[https://jenkins.hogarama.gepardec.at/](https://jenkins.hogarama.gepardec.at/)

More details can be found [here](https://github.com/Gepardec/Hogarama/tree/master/Jenkins)

---------------------------------------------------------------------------------
## Cassandra (cluster)
Documentation can be found [here](https://hub.docker.com/_/cassandra/).

### Start first Cassandra instance
sudo docker run --name cassandra -p 9042:9042 -p 9160:9160 -d cassandra:3.9

### -p 9042:9042 -p 9160:9160
Port 9042 and 9160 are exported.

### Connect to the Cassandra instance
sudo docker run -it --link cassandra --rm cassandra:3.9 sh -c 'exec cqlsh ${IP}'

### Create a new cassandra container and connect to 'cassandra' (*n)
sudo docker run --name cassandra2 -d -e CASSANDRA_SEEDS="$(sudo docker inspect --format='{{ .NetworkSettings.IPAddress }}' cassandra)" cassandra:3.9

### Check the cluster
sudo docker exec -i -t cassandra sh -c 'nodetool status'

### Remove node
sudo docker exec -i -t cassandra sh -c 'nodetool removenode ID'