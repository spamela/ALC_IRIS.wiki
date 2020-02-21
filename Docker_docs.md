## Basic log for what I learned with Docker so far
Before starting, note that if you're going to create a lot of heavy images (typical if building on top of an OS like SL-7), then better do it on a VM at STFC that on your laptop (for memory use)...

### Installation for Ubuntu

Installation on Ubuntu-19.04 is a bit shifty because Docker is only up to 18.04 at the moment, but it is definitely possible, using:

```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable edge test"
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install -y docker-ce
```

### Simple Fortran Hello-World example
Create a directory and go there:

```
mkdir simple_fortran_example
cd simple_fortran_example
```
and create the following files with these contents:<br/>
<br/>**hello_fortran.f90**

```
program hello_fortran
   
  implicit none
   
  integer :: i, n
  real, dimension(:), allocatable :: x
  real*8 :: factor
   
  write(*,*) "Hello fortran!"
  write(*,*) "Reading input file."
   
  open(unit=101, file='hello_fortran_input.txt', status='old', action='read')
    read(101,*) n
    allocate(x(n))
    read(101,*) x
  close(101)
   
  factor = 2.0
  do i = 1,n
    x(i) = x(i) * factor
  end do
   
  open(unit=102, file='hello_fortran_output.txt', status='replace', action='write')
    write(102,*)x
  close(102)
   
  write(*,*) "Results written."
   
end program hello_fortran
```
<br/><br/>**hello_fortran_input.txt**

```
10
10.0 9.0 8.0 7.0 6.0 6.0 7.0 8.0 9.0 10.0
```
<br/><br/>**makefile**

```
all: hello_fortran.o
	gfortran -o hello_fortran hello_fortran.o
hello_fortran.o: hello_fortran.f90
	gfortran -c -g -ffree-line-length-none hello_fortran.f90
clean:
	rm -f hello_fortran.o hello_fortran.exe
```
<br/><br/>
This is an extremely simple fortran program, you can just `make` it and then run it. It will read the file `hello_fortran_input.txt` and multiply its array by the value `factor` and print the result into a file called `hello_fortran_output.txt`.


### Creating an image and container to run the fortran code
Now that we have this, we will create the Docker image for this code. Here we just do a very simple example using a Scientific-Linux image to run a hello-world fortran code.<br/>
Edit the file `Dockerfile` and print the following content to it:

```
FROM sl:7
ENV container docker

MAINTAINER Stan Pamela <stanislas.pamela@ukaea.uk>

RUN yum update -y

RUN yum install -y gcc-gfortran gdb make lapack-devel blas-devel

COPY makefile hello_fortran.f90 hello_fortran_input.txt /hello_fortran_dir/

WORKDIR /hello_fortran_dir/

RUN make

CMD ["./hello_fortran"]
```
This is very straight-forward. To create the image, simply run

```
docker build -t hello_fortran .
```
where the `-t hello_fortran` means that we are tagging this image with the name "hello_fortran".<br/>
Now that the image is created, you can view it by running

```
# docker image ls
REPOSITORY                                                       TAG                  IMAGE ID            CREATED             SIZE
hello_fortran                                                    latest               842dbd1f12ac        53 seconds ago      380MB
```
<br/>
Now that we have the image, we can create/run a container from that image, by doing

```
# docker run hello_fortran
 Hello fortran!
 Reading input file.
 Results written.
```
IMPORTANT: if you are running a code inside the container that takes a long time, run the container in detached mode:

```
docker run -d your_image_name
```
<br/>

### Getting the output
This above is just the printout of the container log, but if we actually want to look at the container itself, to retrieve the input/output files and anything else that was run in the container, we must first retrieve the name of the container, by doing

```
# docker ps -a
CONTAINER ID        IMAGE                     COMMAND                  CREATED             STATUS                     PORTS               NAMES
c219d20a997d        hello_fortran             "./hello_fortran"        2 minutes ago       Exited (0) 2 minutes ago                       determined_ishizaka
```
and then, we can either export the entire container content like this:

```
docker export c219d20a997d > output_tmp.tar
```
or, we can get specific files since we know their location/name inside the container:
```
# docker cp c219d20a997d:hello_fortran_dir/hello_fortran_output.txt ./output_tmp.txt
# cat output_tmp.txt 
 20.0000000       18.0000000       16.0000000       14.0000000       12.0000000       12.0000000       14.0000000       16.0000000       18.0000000       20.0000000
```
<br/>

### Docker Repository

Now have user login for Docker: spamela, usual passwd.<br/>
With this, now can push container images and then run them from any other machine. Tested simple transfer from STFC VM to local Ubuntu and works fine.

### Docker image for JOREK
Before doing the container, it helps at least to make sure you know how to install JOREK on SL-7.<br/>
A simple tutorial can be [[found here for this|JOREK\_SL7]].<br/>
Based on this, we create a simple Dockerfile to build JOREK inside an SL-7 container:

```
# --- Docker file for a JOREK installation on SL-7
FROM sl:7
ENV container docker
MAINTAINER Stan Pamela <stanislas.pamela@ukaea.uk>

# --- Packages and environment
RUN yum update -y
RUN yum install -y gcc-c++ gcc-gfortran gdb make lapack-devel blas-devel openmpi-devel zlib-devel wget perl 
perl-Data-Dumper hdf5 hdf5-devel hdf5-openmpi
ENV PATH="/usr/lib64/openmpi/bin:${PATH}"

# --- Copy JOREK into workdir and go there.
# --- jorek.git is not open-source, so need to copy it directly
# --- ie. you need to have a version of jorek (here called just ./jorek/)
COPY jorek/ /jorek_working_dir/jorek/
ENV HOME="/jorek_working_dir"

# --- Download Scotch and Pastix libraries
WORKDIR /jorek_working_dir/libs/
RUN wget https://github.com/spamela/ALC_IRIS/raw/master/jorek_data/scotch_5.1.tar.bz
RUN wget https://github.com/spamela/ALC_IRIS/raw/master/jorek_data/pastix_5.2.2.22.tar.bz
RUN tar -xvzf scotch_5.1.tar.bz
RUN tar -xvzf pastix_5.2.2.22.tar.bz

# --- Install Scotch
WORKDIR /jorek_working_dir/libs/scotch_5.1/src/
RUN wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/Makefile.inc.scotch
RUN mv Makefile.inc.scotch Makefile.inc
RUN make -j
RUN make -j ptscotch

# --- Install Pastix
WORKDIR /jorek_working_dir/libs/pastix_5.2.2.22/src/
RUN wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/config.in.pastix
RUN mv config.in.pastix config.in
RUN make -j
RUN make -j install

# --- Install JOREK
WORKDIR /jorek_working_dir/jorek/
RUN wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/Makefile.inc.jorek
RUN mv Makefile.inc.jorek Makefile.inc
RUN sed 's/n_tor          = 11/n_tor          = 1/g' models/model303/mod_parameters.f90 > tmp.txt
RUN sed 's/n_plane        = 32/n_plane        = 1/g' tmp.txt > models/model303/mod_parameters.f90
RUN rm tmp.txt  
RUN make -j

# --- Run JOREK Tearing mode example
WORKDIR /jorek_working_dir/run/
RUN cp ../jorek/jorek_model303 .
RUN cp ../jorek/namelist/model300/intear .
#RUN echo "./jorek_model303 < ./intear > ./jorek_output.txt" > job.launch
RUN echo "mpirun -np 1 --allow-run-as-root ./jorek_model303 < ./intear > ./jorek_output.txt 2> tmp.out" > 
job.launch
RUN chmod +x ./job.launch
ENTRYPOINT ["/bin/bash","-c","./job.launch"]
```
build this as

```
docker build -t jorek_test .
docker run jorek_test
```
IMPORTANT: if you are running a JOREK job that takes a long time, run the container in detached mode:

```
docker run -d jorek_test
```
Note I had a bit of trouble getting mpirun to work, and also to get the `<` to be accepted by Docker. Just couldn't find a way with CMD and had to use a script with an ENTRYPOINT...<br/>

### Useful Docker commands
Basic commands like these are essential:
```
# view images:
docker image ls

# view containers:
docker ps -a

# build an image from a place where you have a Dockerfile:
docker build -t my-name .

# launch a container based on an image (note, the "-d" flag is for "detached"):
docker container run --name my-name -d my-name

# a useful way to delete both a container and its image (assuming they are both named "my-name") is:
MY_DOCKER_NAME=my-name ; TMP_STRING=`docker ps -aqf "name=$MY_DOCKER_NAME"` ; TMP_STRING2=`docker image ls | grep $MY_DOCKER_NAME` ; TMP_STRING2=( $TMP_STRING2 ) ; echo $TMP_STRING ${TMP_STRING2[2]} ; docker rm -f $TMP_STRING ; docker rmi -f ${TMP_STRING2[2]}

# log in to the docker registry:
docker login

# build and image that you want to push to your docker registry:
docker build -t docker-username/repository-name:tag-eg-latest .

# push the image up to your docker registry:
docker push docker-username/repository-name:tag-eg-latest

# run container based on registry image:
docker container run --name my-name -d docker-username/repository-name:tag-eg-latest

# execute command inside running container:
docker exec -it container-name pwd

# execute command inside running container from a chosen directory:
docker exec -w /choose/directory/ -it container-name pwd
```


### DAKOTA and DOCKER together
Now, let's try to integrate [[Dakota and Jorek together into Docker|Dakota\_Jorek\_Docker]] containers.<br/>
[[See here|DAKOTA\_apps]] for the Dakota logs.
