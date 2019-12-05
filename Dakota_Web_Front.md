## Running a web front-end for Dakota
This Docker container enables to run an Apache2-PHP server that can deploy other containers.<br/>
The `Dockerfile` was built by combining two different cases, namely Apache2-PHP and Docker-in-Docker.<br/>
Get it with:

```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/Dakota/web_front/
```
The original Dockerfiles can be found in
* Apache2-PHP from: [https://github.com/jpetazzo/dind.git](https://github.com/jpetazzo/dind.git)
* Docker-in-Docker (DinD) from: [https://github.com/alfg/docker-php-apache.git](https://github.com/alfg/docker-php-apache.git)

Install Docker on Ubuntu, and as root user on your machine, build and run the container as:

```
docker build -t spamela2/dakota_web_front:latest .
docker container run --privileged --name web_front -v /var/run/docker.sock:/var/run/docker.sock -p 8080:80 -d web_front
docker container run --privileged --name dakota_web_front -v /var/run/docker.sock:/var/run/docker.sock -v /root/ALC_IRIS/Dakota/web_front/dakota_runs/:/dakota_runs/ -p 8080:80 -d spamela2/dakota_web_front:latest
```

Note that this enables the access of a local directory where things get shared with other containers later on, here the directory <code>/root/ALC_IRIS/Dakota/web_front/dakota_runs/</code>.Then, you can access the web-page by going to:

```
<IP-address>:8080/
```