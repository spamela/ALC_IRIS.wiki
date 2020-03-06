## Running a web front-end for Dakota
This Docker container enables to run an Apache2-PHP server that can deploy other containers.<br/>
The `Dockerfile` was built by combining two different cases, namely Apache2-PHP and Docker-in-Docker.<br/>
Get it with:

```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/VVeb.UQ/
```
The original Dockerfiles can be found in
* Apache2-PHP from: [https://github.com/jpetazzo/dind.git](https://github.com/jpetazzo/dind.git)
* Docker-in-Docker (DinD) from: [https://github.com/alfg/docker-php-apache.git](https://github.com/alfg/docker-php-apache.git)

Install Docker on Ubuntu, and as root user on your machine, build and run the containers as:

```
cd dakota_container
docker build -t dakota_image .
cd -
echo `pwd`/VVebUQ_runs/ > config.in
docker build -t VVebUQ .
docker container run --privileged --name dakota_web_front -v /var/run/docker.sock:/var/run/docker.sock -v /root/ALC_IRIS/VVeb.UQ/VVebUQ_runs/:/VVebUQ_runs/ -p 8080:80 -d VVebUQ
/root/ALC_IRIS/VVeb.UQ/VVebUQ_runs/:/VVebUQ_runs/ -p 8080:80 -d spamela2/dakota_web_front:latestVVebUQ
```

Note-1: It is important to note that you can change the image name 'VVebUQ' of the main app to whatever you wish, but the Dakota image needs to be called 'dakota_image'.

Note that this enables the access of a local directory where things get shared with other containers later on, here the directory <code>/root/ALC_IRIS/VVeb.UQ/VVebUQ_runs/</code>. Also, you may want to push this image to use it directly... Then, you can access the web-page by going to:

```
<IP-address>:8080/
```

Of course, in that case it means you need to make sure the port-8080 is allowed on your machine. At STFC Stack this can be done in the security rules.