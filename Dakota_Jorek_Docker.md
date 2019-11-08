# Integrating Dakota and Jorek into Docker containers
In this log, we attempt to integrate the [[Dakota-Jorek workflow|DAKOTA\_apps]] into Docker.<br/>
First we create a single container that contains both Dakota and JOREK together, then we will try with two separate containers that speak to each other.<br/>
See links for previous logs [[on Dakota|DAKOTA\_apps]] and [[on Docker|Docker\_docs]].
<br/><br/><br/>

## Single container with both Dakota and JOREK
Here again, you need to make sure you have a copy of the JOREK code.<br/>
All the rest can be obtained from unzipping the file:

```
git clone https://github.com/spamela/ALC_IRIS.git
cd ./ALC_IRIS/Dakota/dakota_jorek_docker/
```
which contains the Docker file, as well as the directory that contains all jorek-wrapper scripts. Then, you need to make sure you have the `jorek` code in this directory:

```
cp -r /path/to/jorek/ .
```
After this, you can build and run the image/container as

```
docker build -t my_tag .
docker run -d my_tag
```
This example simply runs a sweep of two parameters (2D-scan). Now, for the more complex workflow described [[here|DAKOTA\_apps]].
<br/><br/><br/>

## Running Workflow of Dakota parameter-sweep followed by Dakota Optimisation
As above, we first run the parameter sweep (again, make sure you have the JOREK code in your working directory):

```
wget https://github.com/spamela/ALC_IRIS/raw/master/Dakota/dakota_jorek_docker.zip
unzip dakota_jorek_docker.zip
cd dakota_jorek_docker
cp -r /location/of/jorek/ .
docker build -t my_tag .
docker run -d my_tag
```
Once your container is running, check it:

```
# docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                  PORTS               NAMES
770149ad2037        my_tag              "/bin/bash -c ./job.…"   5 seconds ago       Up 3 seconds                                agitated_maxwell
```
You can look at the progress by following the output file from the container:

```
# docker cp 770149ad2037:/jorek_working_dir/run_dakota/dakota_jorek.dat .
# cat dakota_jorek.dat 
 %eval_id interface             x1             x2  response_fn_1  response_fn_2  response_fn_3  response_fn_4 
 1            NO_ID              0              0      4.6258362            4.6      2.7620184        2.15418 
 2            NO_ID            0.5              0      4.6015063            4.6      2.8587089      2.3382459 
 3            NO_ID              1              0      4.5662093            4.6      2.2070565      1.9320102 
 4            NO_ID              0            0.5      4.5901075            4.6      2.9717402      2.4064875 
 5            NO_ID            0.5            0.5      4.5793272            4.6      3.5486975      3.0488148 
 6            NO_ID              1            0.5      4.5712351            4.6      3.5736773      3.1244307 
 7            NO_ID              0              1      4.5227703            4.6      3.7051957      2.6489542 
 8            NO_ID            0.5              1      4.5453866            4.6      4.3107491      3.6327689 
 9            NO_ID              1              1      4.5910813            4.6      7.4712725      5.8914037 
```
If you do not have these tabular values it means the runs are still ongoing. Once this run is finished, you can retrieve all the input directories to start the second phase:

```
mkdir run_dakota_optimise
cd run_dakota_optimise
mv ../jorek .
wget https://github.com/spamela/ALC_IRIS/raw/master/Dakota/dakota_optimise.zip
unzip dakota_optimise.zip
docker cp 770149ad2037:/jorek_working_dir/run_dakota/ tmp_dir
mv tmp_dir/workdir_jorek.* .
rm -rf tmp_dir
mv dakota_optimise/Dockerfile.optimise .
mv dakota_optimise/send_dakota_optimisation.perl .
docker build -t my_tag2 -f Dockerfile.optimise .
./send_dakota_optimisation.perl
```
Note: you need to make sure that the tag name "my_tag2" in the file `send_dakota_optimisation.perl` corresponds to the name you used for the `docker build` command.
<br/><br/><br/>

## Dakota container running scans based on separate Jorek container
### Single Jorek container
First you need an individual Jorek container. This can be found in:

```
git clone https://github.com/spamela/ALC_IRIS.git
cd ./ALC_IRIS/Dakota/dakota_jorek_separate_containers/jorek_container/
```
This image contains a few simple scripts.
* The waiting_for_actions.sh script will be launched inside the container.<br/>It just runs a sleeping loop to keep the container alive for actions to be executed from outside.
* The job.launch is a script that will be used to run an executable.<br/>It takes 3 arguments as input: executable, input-file and output-file

To build and run this image, you can use the following commands:

```
docker build -t jorek_alone .
docker container run --name jorek_alone -d jorek_alone
```
Once the container is running, you can execute Jorek jobs inside that container. Note here we assume you want to run "your-input-file" that you first need to copy into the container, but of course you can use an input file from the jorek/namelist/model300 for example:

```
docker exec -it jorek_alone mkdir /jorek_working_dir/run
docker cp your-input-file <container-id>:/jorek_working_dir/run/
docker exec -w /jorek_working_dir/run -it jorek_alone ../job.launch ../jorek/jorek_model303 ./your-input-file jorek_output.txt
```

### Single Dakota container
Now, the isolated container for Dakota, which you can get from:

```
git clone https://github.com/spamela/ALC_IRIS.git
cd ./ALC_IRIS/Dakota/dakota_jorek_separate_containers/dakota_container/
```
and build/run/test using the commands:

```
docker build -t dakota_alone .
docker container run --name dakota_alone -d dakota_alone
docker exec -it dakota_alone dakota -version
```