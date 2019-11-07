## Create an entry point at STFC OpenStack

In order to create K8s nodes on STFC OpenStack, first we need a VM as entry point.<br/>
For this, created an Ubuntu VM with ssh access.<br/>
Configuration does not matter since this will only be used to transfer to other nodes.<br/>
Once the VM is created, need to assign it a floating IP, which can then be used to ssh onto STFC.<br/>
On the entry VM, added an environment file `.stan_env` for comfort:

```
export PS1='\[\e[1;31m\][\u@130.246.215.159:\w]\[\e[0;37m\] '
alias ls='ls --color'
alias lst='ls -lts'
alias grep='grep -i'
alias kkill='kill -9 %'
```
<br/>

## The Quick Way, using a micro cluster
Based on A.Lahiff's log [https://github.com/alahiff/piezo](https://github.com/alahiff/piezo), we deploy the minimal requirements for a development version of Piezo.<br/>
Obviously before doing any of this, you need access to a VM, eg. on STFC OpenStack. It should be at least 4 cores and 4GB memory.

### Docker
**NOT NEEDED WITH A REAL K8S CLUSTER**<br/>
First install Docker. Note it is important NOT to use <code>snap</code> to install Docker, which is the usual way. For some reason (as I am writing this), snap gets the Docker-version-18, which fails to build the Docker image of Centos from CERN (issue with privileges on the /etc/ directory). Instead, installing Docker with aptitude gets Docker-version-19, which seems to be ok building the CERN Centos image... To install, run the following commands:
 sudo apt update
 sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
 curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
 sudo apt-key fingerprint 0EBFCD88 # (optional, just to check you have the long key...)
 sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
 sudo apt-get update
 sudo apt-get install docker-ce docker-ce-cli containerd.io

=== MicroK8s ===
'''NOT NEEDED WITH A REAL K8S CLUSTER'''<br/>
Then, install MircoK8s, which enables to deploy a small virtual K8s cluster on a single VM:
 snap install microk8s --classic
 microk8s.enable dns
 microk8s.enable dashboard
 snap alias microk8s.kubectl kubectl
 kubectl get pods --all-namespaces
<br/>
Importantly, you need to enable IP-forwarding if you are using a microK8s, by running:
 sudo iptables -P FORWARD ACCEPT
You can check that DNS is working after that by running the [[DNS_tests_on_K8s|busybox test]].<br/>
<br/>

== Create VMs on STFC OpenStack ==

Created three nodes named K8s01, K8s02, K8s03.<br/>
K8s01 is intended to work as the master K8s node.<br/>
Used Ubuntu-Bionic-noGui, with flavour "c1.medium" (2 cores, 4GB-RAM, 40GB-disk), with ssh access.<br/>
Note: On STFC OpenStack, you need to specify, in the security settings, that the Master node is a Kubernetes-Master, and that the nodes are Kubernetes-Nodes.<br/>

'''Important details:'''
* if you are recreating VMs on STFC, you may end up with the same IP address(es) you had before. In that case, you won't be able to ssh onto the new VM, because you will first need to rewrite the ssh-key, by running, for example<br/><code>ssh-keygen -f "/root/.ssh/known_hosts" -R "192.168.251.27"</code><br/>Also, you will need to ssh at least once onto the VM, to recreate your key.<br/>Both these steps are important, otherwise Ansible will fail to get onto your VMs to install everything for K8s (see below).
* When you create new VMs you need to check that all aptitude installations are finished before doing anything. For example, if you try <code>apt-get install python-tk</code> or any other package, and <code>apt</code> tells you it cannot get the lock, it means the Ubuntu image is basically still being constructed on the VM, you need to wait a bit, typically around 5min.<br/>
<br/>

== Configuring Security Rules on STFC OpenStack ==

It turns out that you do need a specific security rule for K8s clusters. The nodes one the K8s clusters can speak to each others, this was fine already, because A.Lahiff had already configured the security rules for the K8s Master and Nodes, to open the correct TCP ports, which need to be:
 Master Nodes:
 TCP     6443*       Kubernetes API Server
 TCP     2379-2380   etcd server client API
 TCP     10250       Kubelet API
 TCP     10251       kube-scheduler
 TCP     10252       kube-controller-manager
 TCP     10255       Read-Only Kubelet API
<br/>
 Slave Nodes:
 TCP     10250       Kubelet API
 TCP     10255       Read-Only Kubelet API
 TCP     30000-32767 NodePort Services
However, this is for the nodes, not for the pods. For the pods, you need the K8s network to be configured correctly. This is done with Flannel (see .yml file below to set up the master node). On their website [https://github.com/coreos/flannel/blob/master/Documentation/troubleshooting.md https://github.com/coreos/flannel/blob/master/Documentation/troubleshooting.md] they explain that you need to allow the UDP port on the master node to enable sending communications. This is done by editing the STFC cloud security groups <code>Network->SecurityGroups->KubernetesMaster</code> and <code>Network->SecurityGroups->KubernetesNode</code> and adding the rules with
 Direction      Ether   Prot.   Port    Remote-IP
 Ingress        IPv4    UDP     8285    0.0.0.0/0
 Ingress        IPv4    UDP     8472    0.0.0.0/0
After doing this, the DNS busybox test (see [[DNS_tests_on_K8s|DNS tests on K8s]]) worked perfectly:
 kubectl exec -ti busybox -- nslookup kubernetes.default
 Server:    10.96.0.10
 Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
 Name:      kubernetes.default
 Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local
Note: More info on [https://github.com/coreos/coreos-kubernetes/blob/master/Documentation/kubernetes-networking.md https://github.com/coreos/coreos-kubernetes/blob/master/Documentation/kubernetes-networking.md]
<br/>
In addition, if using a Minio client instead of the S3-ECHO server, you need to enable port #9000 (see [[Piezo_with_Minio|Piezo_with_Minio]])<br/>
<br/>

== Create Ansible basics to deploy onto all IPs ==

Following [https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04 https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04],
installed Ansible on the ssh-entry point:<br/>
 sudo apt update
 sudo apt install software-properties-common
 sudo apt-add-repository ppa:ansible/ansible
 sudo apt update
 sudo apt install ansible
<br/>
Following from the same website, created a hosts file in a new directory <code>~/kube-cluster</code>:<br/>
<code>~/kube-cluster/hosts</code><br/>
containing the following groups:
 
 [masters]
 master ansible_host=192.168.251.27 ansible_user=root
 
 [workers]
 worker1 ansible_host=192.168.251.42 ansible_user=root
 worker2 ansible_host=192.168.251.15 ansible_user=root
 
 [all:vars]
 ansible_python_interpreter=/usr/bin/python3
<br/>
where we have used our three STFC K8s IP addresses.<br/>
Note that at this point, this tutorial website creates a new <code>ubuntu</code> user with sudo rights. The argument is that then there's less risk that sodu things will be done by mistake. But if the user has sudo rights anyway, not sure there is much point. So the rest is just done as <code>root</code> instead.<br/>
<br/>

== Deploy K8s dependencies on the hosts ==

Now, we use Ansible to deploy the dependencies to be installed. Again, from that same website, create the file <code>kube-dependencies.yml</code>:
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Kubernetes/kube-dependencies.yml
And then ran the command<br/>
<code>ansible-playbook -i hosts  --private-key=~/.key_stan ~/kube-cluster/kube-dependencies.yml</code><br/>
<br/>

== Set up Master node ==

Now, to set up the master node, by creating the file <code>master.yml</code>:
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Kubernetes/master.yml
And execute with the command<br/>
 ansible-playbook -i hosts  --private-key=~/.key_stan ~/kube-cluster/master.yml
Then, by logging into the master node and executing <code>kubectl get nodes</code> should confirm that you are the master.<br/>
<br/>

== Set up the worker nodes ==

Create the new file <code>workers.yml</code> with the following content:
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Kubernetes/workers.yml
And execute the following command:<br/>
 ansible-playbook -i hosts  --private-key=~/.key_stan ~/kube-cluster/workers.yml
Note! It may be necessary to reboot, either your master node, or your entry-node, or both, otherwise the command hangs forever when joining the nodes...<br/>
<br/>


== Useful K8s commands ==
Get info:
 kubectl get nodes
 kubectl get events
 kubectl get pods --all-namespaces
 kubectl get deployments --all-namespaces
 kubectl get svc
 kubectl logs -f -n <namespace> <pod-name>
Delete pods. Note it is not the same to delete a pod and to delete a deployment. When you delete a pod by doing
 kubectl delete pod <pod-name> --grace-period=0
if it is configured to restart, it will. If you want to stop this from hapenning, you need to kill the deployment:
 kubectl delete -n <name-space> deployment <name>
Note you can get deployments with the command:
 kubectl get deployments --all-namespaces
<br/>

== Testing RBAC Roles ==
Also, a very useful test to check RBAC is working properly on your K8s cluster is to follow [https://medium.com/@rschoening/read-only-access-to-kubernetes-cluster-fcf84670b698 this blog]. Basically, it just runs a pod on the cluster, and then tries to do a "get pods" from that pod, to check that the service-account of the pod has access to other namespaces. You can do this very easily by having the file <code>test-rbac.yaml</code> with the content
 apiVersion: v1
 kind: Pod
 metadata:
   name: test
 spec:
   serviceAccountName: spark
   containers:
   - name: test
     image: alpine
     args:
     - sleep
     - "1000000"
and then applying it with
 kubectl apply -f test-rbac.yaml
once the pod is running, you need to install <code>kubectl</code> on it, using the following commands:
 kubectl exec test apk add curl
 kubectl exec test -- curl -o /bin/kubectl https://storage.googleapis.com/kubernetes-release/release/v1.12.0/bin/linux/amd64/kubectl
 kubectl exec test -- chmod +x /bin/kubectl
Note that this pod is running with the serviceAccount <code>spark</code>, which can simply be linked to the Roles following what is done in Piezo (ie. see [[Piezo_docs#Spark|Piezo_docs#Spark]], or simply create your own ServiceAccount following [https://medium.com/@rschoening/read-only-access-to-kubernetes-cluster-fcf84670b698 the blog]).<br/>
Once the RBAC role has been set for the ServiceAccount <code>spark</code>, you can get pods from inside that pods, using the command:
 kubectl exec test kubectl get pods
<br/>

== Creating a secret for Docker on K8s ==

So, this may seem very straight forward to many, but not to me. Basically creating a secret means you are writing your Docker password on your K8s master. I think. This is sort of hidden by being base64-encoded. Because I don't want to use my personal login/passwd to test all this, I created another Docker login: [spamela2,spamela2_ukaea]. So to create the secret, you first encode this into base64:
 echo -n 'spamela2' |base64
 c3BhbWVsYTI=
 echo -n 'spamela2_ukaea' |base64
 c3BhbWVsYTJfdWthZWE=
and then put this into a file <code>myfirstsecret.yml</code>:<br/>
 apiVersion: v1
 kind: Secret
 metadata:
   name: myfirstsecret
 type: Opaque
 data:
   username: c3BhbWVsYTI=
   password: c3BhbWVsYTJfdWthZWE=
and then run the command
 kubectl apply -f ./myfirstsecret.yaml
