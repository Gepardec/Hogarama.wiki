This page describes the different docker images and their configuration.

The central docker image is jwilder/nginx-proxy. It is a reverse proxy to route http(s) requests to other containers.

## jwilder/nginx-proxy
Documentation can be found [here](https://github.com/jwilder/nginx-proxy).
To start this container:
sudo docker run --name nginx-proxy -d -p 80:80 -p 443:443 --restart=always -v /home/ec2-user/Docker/NginxProxy:/etc/nginx/certs -v /var/run/docker.sock:/tmp/docker.sock:ro --security-opt=label:type:docker_t  jwilder/nginx-proxy 

### -p 80:80 -p 443:443
Port 80 and 443 is exported.

### -v /home/ec2-user/Docker/NginxProxy:/etc/nginx/certs
Is where the certificates are for https

### -v /var/run/docker.sock:/tmp/docker.sock:ro
This docker container recognises when an other container is started. It checks if a environment variable VIRTUAL_HOST is set for the other container.
To view which containers are recognized by nginx: 
sudo docker exec -it nginx-proxy cat /etc/nginx/conf.d/default.conf

### --security-opt=label:type:docker_t
Is for selinux security. Without it docker does not have the permission for the connected folders

## sonatype/nexus3
This container is our nexus3. Documentation can be found [here](https://hub.docker.com/r/sonatype/nexus3/).
To start this container:
sudo docker run -d --name nexus -e JAVA_MIN_MEM=128m -e VIRTUAL_HOST=nexus.hogarama.gepardec.at -e VIRTUAL_PORT=8081 -v /data/nexus/nexus-data/:/nexus-data  --security-opt=label:type:docker_t  sonatype/nexus3

## -e VIRTUAL_HOST=nexus.hogarama.gepardec.at -e VIRTUAL_PORT=8081
Sets the domain name for the nginx-proxy. So when the nginx-proxy gets a http call to nexus.hogarama.gepardec.at it is forwarded to the nexus container to port 8081

## -v /data/nexus/nexus-data/:/nexus-data
/data/nexus/nexus-data/ is the attached volume in aws. For documentation see [here](https://sites.google.com/a/gepardec.com/internal/hogarama).
/nexus-data is the mapped folder in the container.

## --security-opt=label:type:docker_t
selinux security issue.

---------------------------------------------------------------------------------
# Cassandra (cluster)
Documentation can be found [here](https://hub.docker.com/_/cassandra/).

## Start first Cassandra instance
sudo docker run --name cassandra -p 9042:9042 -p 9160:9160 -d cassandra:3.9

### -p 9042:9042 -p 9160:9160
Port 9042 and 9160 are exported.

## Connect to the Cassandra instance
sudo docker run -it --link cassandra --rm cassandra:3.9 sh -c 'exec cqlsh ${IP}'

## Create a new cassandra container and connect to 'cassandra' (*n)
sudo docker run --name cassandra2 -d -e CASSANDRA_SEEDS="$(sudo docker inspect --format='{{ .NetworkSettings.IPAddress }}' cassandra)" cassandra:3.9

## Check the cluster
sudo docker exec -i -t cassandra sh -c 'nodetool status'

## Remove node
sudo docker exec -i -t cassandra sh -c 'nodetool removenode ID'