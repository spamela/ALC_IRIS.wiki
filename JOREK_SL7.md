## Building JOREK on an SL-7 machine

### Create the SL-7 VM
This can be done on the STFC openStack for example, [see here](https://github.com/spamela/ALC_IRIS/wiki#vms-at-stfc) and also [[there|Kub_docs#Create\_VMs\_on\_STFC\_OpenStack]] for more details.<br/>
Note that when logging onto an Ubuntu VM, you can use the username `root`, but this does not work for SL-7, you need to use your STFC-openStack username (spamela in my case).<br/>
<br/>

### Installing all the requirements
Once you have an SL-7 VM, ssh onto it and install these packages<br/>
<br/>This takes care of perl language-warning printouts:

```
export LANGUAGE=en_US.UTF-8 ; export LANG=en_US.UTF-8 ; export LC_ALL=en_US.UTF-8
```
<br/>This installs the required libraris and compilers:

```
sudo yum install -y gcc-c++ gcc-gfortran gdb make lapack-devel blas-devel openmpi-devel zlib-devel git wget perl perl-Data-Dumper libicu-devel.i686 libicu-devel.x86_64 hdf5-openmpi compat-openmpi16
```
<br/>This makes sure the compilers are in your path:

```
export PATH=/usr/lib64/openmpi/bin:$PATH
```
<br/>

### Install Scotch/Pastix libraries
Download the Scotch and Pastix libraries:

```
mkdir libs
cd libs
wget https://github.com/spamela/ALC_IRIS/raw/master/jorek_data/scotch_5.1.tar.bz
wget https://github.com/spamela/ALC_IRIS/raw/master/jorek_data/pastix_5.2.2.22.tar.bz
tar -xvzf scotch_5.1.tar.bz
tar -xvzf pastix_5.2.2.22.tar.bz
```
Install Scotch:

```
cd ~/libs/scotch_5.1/src/
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/Makefile.inc.scotch
mv Makefile.inc.scotch Makefile.inc
make -j
make -j ptscotch
```
Install Pastix:

```
cd ~/libs/pastix_5.2.2.22/src/
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/config.in.pastix
mv config.in.pastix config.in
make -j
make -j install
```
<br/>

### Install JOREK
Download the JOREK code. Note: you need to have access to jorek for this, on request at [https://jorek.eu](https://jorek.eu), and you need to create an ssh-rsa key and add it to the git ITER server:

```
cd ~/
git clone ssh://git@git.iter.org/stab/jorek.git -b develop
```
Install JOREK:

```
cd ~/jorek/
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/jorek_data/Makefile.inc.jorek
mv Makefile.inc.jorek Makefile.inc
sed 's/n_tor          = 11/n_tor          = 1/g' models/model303/mod_parameters.f90 > tmp.txt
sed 's/n_plane        = 32/n_plane        = 1/g' tmp.txt > models/model303/mod_parameters.f90
rm tmp.txt 
make -j
```
<br/>

### Run a simple JOREK test
We just run the small Tearing-mode test-case:

```
cd ~/
mkdir run
cd run/
cp ~/jorek/namelist/model300/intear .
mpirun -np 1 ~/jorek/jorek_model303 < ./intear
```
