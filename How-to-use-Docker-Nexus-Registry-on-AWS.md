## Pre-step
Download the certificate from AWS **/data/sandbox/Docker/NginxProxy/certs**
Configure certificates on your local machine using following [manual](https://docs.docker.com/registry/insecure/#docker-still-complains-about-the-certificate-when-using-authentication)

## Auth
To connect the local docker client to the Docker Nexus registry type:
```
docker login dockerrep.hogarama.gepardec.at
```

You will be asked to enter **username** and **password**. Herbert can give it to you!

## Run
Now you are able to run every docker image from the nexus registry, e.g.:
```
docker run --rm -it -p 8080:8080 -p 9990:9990 dockerrep.hogarama.gepardec.at/hogajama
```

## Uploading of own images
Select local image to be upload (e.g. *hogajama*). We need its **id**:
```
docker images
```


Create tag:
```
docker tag e831a6a3dbe2 dockerrep.hogarama.gepardec.at/hogajama
```

Push tag to registry:
```
docker push dockerrep.hogarama.gepardec.at/hogajama
```