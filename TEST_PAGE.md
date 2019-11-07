## Documentation for ALC-IRIS works
<br/><br/><br/>
[[TEST PAGE|TEST\_PAGE]]

### Deploying ditto at CCFE

Was given a VM by Codas. Address is ditto.apps.l and created a "ditto" user next to root.<br>
psswd: ditto2echo4culham <br>
This VM is a Scientific Linux, so use yum instead of apt for all installs.<br>

There, deployed a ditto server using the official documentation [https://github.com/ukaea/ditto/wiki/Deployment](https://github.com/ukaea/ditto/wiki/Deployment) <br>
Server address is ditto.apps.l:8888 <br>
Tested, however Ditto does not use multi-threads, meaning if you launch 10 Ditto requests, they will just queue each other, very inefficient. <br>
Now one of the main goals is to do this multi-threading. Speak to J.Hollocombe about this, he knows how to do it by hiding multiple Ditto services behind a single URL/port.
<br>
Still need to mount LUSTRE on it. This looks like it won't be possible though. Codas said they can't do it...<br>
<br/><br/><br/>

### Mounting LUSTRE, see email from Shaun 16/05/19

* See [http://wiki.lustre.org/Mounting_a_Lustre_File_System_on_Client_Nodes](http://wiki.lustre.org/Mounting_a_Lustre_File_System_on_Client_Nodes) for details on how to mount
* and [http://wiki.lustre.org/Installing_the_Lustre_Software#Lustre_Client_Software_Installation](http://wiki.lustre.org/Installing_the_Lustre_Software#Lustre_Client_Software_Installation) for installation of the right sources as these are available (allegedly) in EPEL, they are free to use. <br/>
Note: better use the repo file from [http://wiki.lustre.org/Installing_the_Lustre_Software#Using_YUM_to_Manage_Local_Software_Provisioning](http://wiki.lustre.org/Installing_the_Lustre_Software#Using_YUM_to_Manage_Local_Software_Provisioning)

Using command <code>df</code> on CUMULUS, found the address of LUSTRE as:
10.148.0.45@o2ib:/lustrefs

However, when trying to ping this from the ditto VM, I got nothing.
Sent a MARVAL request to D.Robson to check if it is possible to do this (it seems LUSTRE is on a separate network, which I think is what D.Robson meant in the first place...)
<br/><br/><br/>

### VVUQ Dakota and VECMA applications
Record log of activities for VVUQ using Dakota and VECMA applications.
* [[VECMA applications|VECMA\_apps]]
* [[DAKOTA applications|DAKOTA\_apps]]
* [[Docker applications|Docker\_docs]]
* [[Dakota-Jorek-Docker integration|Dakota\_Jorek\_Docker]]
<br/><br/><br/>

### VMs at STFC

Need to login at the STFC openstack to start VMs on their cluster:<br/>
[https://openstack.stfc.ac.uk/project/instances/](https://openstack.stfc.ac.uk) <br/>
username spamela, usual passwd.<br/>
There, you can create VMs with floating IP's and then ssh onto them.<br/>
Careful, we have shared rights for the whole CCFE group. This means I can delete any VM if I wish to! At the moment, it's only A.Lahiff running there, so don't touch anything that's not yours!!! <br/>
There is a little trick when creating a floating IP for ssh connection: apparently only one of the two proposed floating IP's works, don;t know why. <br/>
Also, when you create a key, make sure you copy it in your local computer, and <code>chmod 600,</code>. Then, you can ssh onto the VM with:<br/>
<code>
ssh -X -i KEY_NAME root@ip-address
</code>
<br/><br/><br/>

### Getting started with Piezo
This is everything, but the most important links are these two:<br/>
[[Create a Kubernetes cluster|Kub_docs]]<br/>
[[Install Piezo on K8s cluster|Piezo_docs]]<br/>
<br/>
First need to get to grips with basic cloud computing:<br/>
* '''OpenStack''' [https://en.wikipedia.org/wiki/OpenStack](https://en.wikipedia.org/wiki/OpenStack)<br/>This is the basic technology to give you access to clusters. The one we use at the moment is the STFC OpenStack [https://openstack.stfc.ac.uk](https://openstack.stfc.ac.uk) which enables you to create VMs. Then you can either create a large VM and set up a virtual Kubernetes cluster on it (eg. minikube), or you can create several VMs and then join them together into a real Kubernetes cluster. Login at STFC OpenStack is spamela, usual password.
* '''Docker''' [https://en.wikipedia.org/wiki/Docker_(software)](https://en.wikipedia.org/wiki/Docker_(software))<br/>Docker is the containerization tool.
** Official tutorial: [https://docs.docker.com/get-started/](https://docs.docker.com/get-started/)
** [[My own Docker learning logs|Docker_docs]]
* '''Kubernetes''' [https://en.wikipedia.org/wiki/Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) and tutorial: [https://kubernetes.io/docs/tutorials/](https://kubernetes.io/docs/tutorials/)
** Tutorial to deploy K8s on a set of machines (to try with a set of VMs on STFC) [https://www.marcolancini.it/2019/blog-deploy-kubernetes-lab/#option-3---deploy-a-multi-node-production-ready-kubernetes-cluster](https://www.marcolancini.it/2019/blog-deploy-kubernetes-lab/#option-3---deploy-a-multi-node-production-ready-kubernetes-cluster)
** Another tutorial that looks nice: [https://dzone.com/articles/kubespray-10-simple-steps-for-installing-a-product](https://dzone.com/articles/kubespray-10-simple-steps-for-installing-a-product)
** [[My own Kubernetes learning logs|Kub_docs]]
* '''Spark''' [https://spark.apache.org/](https://spark.apache.org/)<br/>Spark is the tool that enables you to exploit a Kubernetes cluster (or any cluster). It spawns jobs over the available nodes of your cluster. In a sense, it is similar to MPI in the sense that it parallelises your applications to make them faster. You have data on your cluster that you want to analyse, it will send your jobs on multiple nodes and these will then communicate back to the master node. Obviously, since Spark runs your applications on a Kubernetes cluster, these are typically containerised with Docker.
* '''Ditto''' See above. This is an application that is used to upload data/codes directly onto the ECHO S3 server at STFC. The idea then is that the ECHO server is accessible from your STFC Kubernetes cluster.
* Minio [https://en.wikipedia.org/wiki/Minio](https://en.wikipedia.org/wiki/Minio)<br/>Probably won't be used much, A.Lahiff uses Minio to set up a server on a Kubernetes cluster, in order to be able to upload stuff on the cluster, ie. stuff that you can then run using Spark via Piezo. However for us the end goal is to run Piezo jobs reading data/codes directly from the ECHO S3 server at STFC. So, Minio is nice for development. Where you would upload data/codes on ECHO using Ditto, with Minio you can just upload things directly on the Kubernetes cluster to test other aspects of your tools.
* '''Piezo''' [https://github.com/ukaea/piezo/wiki](https://github.com/ukaea/piezo/wiki)<br/> This is basically a user-interface to Spark. Someone who knows what he/she's doing would probably just upload things directly onto ECHO, or even directly onto the cluster with Minio, and then use Spark directly to run jobs. So, both Ditto and Piezo are meant to provide a friendly user-interface for people who have no idea how cloud computing works, and who do not even need to know anything about Spark, Kubernetes, maybe even Docker.<br/>Now, there are several way to deploy Piezo it seems, with the main differences being what cluster you are using it on. The wiki from Tesela uses Harbor/Vagrant to deploy a virtual cluster, on which you then deploy Spark, and then deploy Piezo on top. The wiki from A.Lahiff [https://github.com/alahiff/piezo](https://github.com/alahiff/piezo) deploys the cluster using Microk8s, ie. Micro-Kubernetes, which is also just for development.<br/>There were some very strange issues with how all the tools are deployed. Particularly, <code>snap</code> seems to be very popular in the cloud world. But somehow it can sometimes give versions of tools that do not seem to be up-to-date. Hence, here is my own tutorial to try and do all this my own way...
** [[My own Piezo learning logs|Piezo_docs]]
* '''Helm''' This is a bit like <code>snap</code> and <code>aptitude</code>, except that it is specifically for K8s clusters. It is needed to install an <code>ingress</code> controller (gives external access to your K8s cluster), and <code>Spark</code>.
** [[Important basic info about setting up Helm on a K8s cluster|Helm_docs]]
* '''ingress''' In K8s, Pods cannot be seen from outside the cluster itself. To allow this, you need the <code>ingress</code> controller. So this is needed to access Piezo which itself is deployed on a Pod inside the K8s cluster. Note that this enables someone at STFC to access the Piezo app on the cluster, but this is still shielded from outside STFC, meaning that you will still need to be logged onto an STFC VM to access Piezo (unless you create a bridge through an STFC OpenStack floating-IP to the Piezo app, but I'm not sure how to do that yet). 
* HARBOR [https://goharbor.io/](https://goharbor.io/)<br/>Harbor probably won't be used for now. It's another way to set up VMs on a local machine to deploy a development cluster on it, but I doubt this can be used for production anyway...


* Once this is done, need to be able to run test codes on ECHO data using the STFC cluster.
* Then, need to get started with VVUQ, possibly Dakota or others.

<br/><br/>
* Summary graph
<img src="https://github.com/spamela/ALC_IRIS/blob/master/plots_and_images/Cloud_Computing_Graph.png" width="1400">
