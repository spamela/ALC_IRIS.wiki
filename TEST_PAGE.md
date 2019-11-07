## Recent Developments and Bugs
It appears Piezo is broken. As far as I can tell, the reason for this is a deprecated version of a SPARK image that Piezo fetches from CERN (see Dockerfile in ~/piezo/Spark/). This CERN image already caused issues in the past with Docker versions (see [[Kub\_docs#Docker|Kub\_docs#Docker]]). In a Piezo github post [https://github.com/ukaea/piezo/issues/71](https://github.com/ukaea/piezo/issues/71), Rob Clegg (main Tessella developer of Piezo) mentioned that the standard Spark supports Prometheus but not Python, while the CERN Spark image supports Python but not Prometheus, and therefore he needed a mix of both. This sounds very dirty to me. I tried using more recent versions of that CERN Spark image, and it does not even Docker-build because it requires access to some CERN intranet URL! In other words, Piezo is broken because of a deprecated CERN image, which we cannot upgrade! The website with the images and Dockerfiles are [https://gitlab.cern.ch/db/spark-service/docker-registry/blob/master/spark/Dockerfile](https://gitlab.cern.ch/db/spark-service/docker-registry/blob/master/spark/Dockerfile) and [https://gitlab.cern.ch/awg](https://gitlab.cern.ch/awg)
<br/>
Now it seems the only viable long-term solution is to get rid of that CERN image and deconstruct that Dockerfile to extract exactly what we need, using the correct standard Spark version. But I have no idea how long that could take...
<br/>
At the moment, both K8s and the latest MicroK8s version break this Spark version mismatch. The problem appears when running Spark. At first sight, Piezo seems to be running fine, but when the Spark driver-pod tries to send exec-pods, it gets 403 connection errors. Note that this has nothing to do with the RBAC privileges, I tested this sending exec jobs from running pods and it works just fine. This exact problem has been diagnosed in some other forums, like [this one here](https://issues.jenkins-ci.org/browse/JENKINS-59000?page=com.atlassian.jira.plugin.system.issuetabpanels%3Aall-tabpanel) or [that one here](https://stackoverflow.com/questions/57643079/kubernetes-watchconnectionmanager-exec-failure-http-403) for example.
<br/>
The only working version I could obtain was by running an old version of MicroK8s, ie. by installing it with

```
snap install microk8s --channel=1.13/stable --classic
```
instead of
```
snap install microk8s --classic
```
(see [[Kub\_docs#MicroK8s|Kub\_docs#MicroK8s]])<br/>
In other words, there is no production version of Piezo that can run on a real K8s cluster at the moment...

## Deploying Piezo on a K8s cluster

<br/>
Based on A.Lahiff's log [https://github.com/alahiff/piezo](https://github.com/alahiff/piezo), we deploy the minimal requirements for a development version of Piezo.<br/>
Obviously before doing any of this, you need access to a K8s cluster, eg. on STFC OpenStack. Please see [[Kub\_docs|Kub\_docs]]
<br/>

### Piezo
Note: if doing this on a real K8s cluster, you first need to ssh onto the Master node to do all this.<br/>
Then, build the Piezo Docker image that will deployed on this mini K8s cluster (note: of course use your own Docker username instead of `spamela2`):

```
git clone https://github.com/ukaea/piezo.git
cd piezo
docker build -t spamela2/piezo-web-app:latest .
docker login
docker push spamela2/piezo-web-app:latest
cd Spark
docker build -t spamela2/spark-piezo:latest .
docker push spamela2/spark-piezo:latest
```
<br/>
Once this is done, create the priority class, such that if Piezo misbehaves, ie. too many job requests (I think), the K8s Pod running Piezo itself will be the last to go down.

```
cd ~/piezo/Kubernetes/
kubectl create -f piezo-priority-class.yaml
```
<br/>

### Helm
`helm` is a bit like `snap` and `aptitude`, except that it is specifically for K8s clusters. It is needed to install an `ingress` controller (gives external access to your K8s cluster), and `Spark`. To install helm, normally, you would run:

```
snap install --classic helm
helm init
helm ls # might need to wait a minute or two after 'helm init' for it finished
kubectl get pods --all-namespaces # should show you the helm pod 'Tiller' is working
```
<br/>
However, strangely, on a K8s master `helm ls` fails with the error

```
 Error: configmaps is forbidden: User "system:serviceaccount:kube-system:default" cannot list resource "configmaps" in API group "" in the namespace "kube-system"
```
Found a solution which fixed the problem by running the installation as:

```
snap install --classic helm
helm init
kubectl get pods --all-namespaces # to make sure the pod 'Tiller' is working
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'      
helm reset --force
helm init --service-account tiller --upgrade
```
but I didn't try to understand further. Helm seems to be a bit shaky...<br/>
<br/>

### Ingress
In K8s, Pods cannot be seen from outside the cluster itself. To allow this, you need the `ingress` controller. So this is needed to access Piezo which itself is deployed on a Pod inside the K8s cluster. Note that this enables someone at STFC to access the Piezo app on the cluster, but this is still shielded from outside STFC, meaning that you will still need to be logged onto an STFC VM to access Piezo (unless you create a bridge through an STFC OpenStack floating-IP to the Piezo app, but I'm not sure how to do that yet). To install ingress, run

```
helm install stable/nginx-ingress --set controller.service.nodePorts.http=31856 --set controller.priorityClassName=piezo-essential --set defaultBackend.priorityClassName=piezo-essential
```
<br/>

### Spark
This was initially a mistake when I tried with a MicroK8s cluster. You need to be patient with clusters, basically I tried to execute the `microk8s.enable dns` too fast, before the cluster was in place, and I didn't realise the command had failed. After that, without the DNS, of course the Spark webhook did not work.<br/>
However, when trying to do this on a real K8s cluster made of several VMs, it still does not work, and that's out of my hands, because the STFC Cloud needs to be configured to allow DNS between VMs. Read more about DNS tests on K8s: [[Testing DNS on a K8s cluster|DNS\_tests\_on\_K8s]]<br/><br/>
To install `Spark`, with the standard commands:

```
cd ~/piezo/Kubernetes/
helm repo add incubator http://storage.googleapis.com/kubernetes-charts-incubator
helm install incubator/sparkoperator --namespace spark-operator --set enableWebhook=true --set metrics-labels=app_type
kubectl apply -f spark-rbac.yaml
kubectl create clusterrolebinding spark-role --clusterrole=edit --serviceaccount=default:spark --namespace=default
```
IMPORTANT NOTE ABOUT THE RBAC!<br/>
The spark-rbac.yaml seems wrong to me. Piezo needs to have access to sparkapplications (that's the most basic to get job-status for example), but this rbac file does not specifically allow this, presumably because, once again, all the piezo development was done using fake K8s clusters which do not have the same level of security as a real K8s cluster. Therefore, the lines
```
- apiGroups: 
  - "sparkoperator.k8s.io"
  resources: ["sparkapplications", "scheduledsparkapplications"]
  verbs:
  - "*"
```
should be added to the file, like this: [[spark-rbac.yaml|new-spark-rbac-file]], and the Piezo app should be deployed with the corresponding `serviceAccountName: spark` (see below).<br/><br/>
To see your Spark Pod, you can run
 # kubectl get pods --namespace=spark-operator
 NAME                                           READY   STATUS    RESTARTS   AGE
 quaffing-lion-sparkoperator-7fc78fc586-87ldz   1/1     Running   0          2d20h
<br/>

=== Connecting Piezo to a data server ===
In order to access data, the Piezo app needs to connect to an S3 server. This can be done in two ways:<br/>
* [[Piezo_with_Minio|using a Minio server]]
* [[Piezo_with_ECHO|using the STFC ECHO server|]]
<br/>

=== The Piezo Configuration file ===
The credentials of the S3 server Piezo connects to are inside the file
 ~/piezo/piezo_web_app/PiezoWebApp/configuration.ini
which you need to create. You can use the file example_configuration.ini in that same directory, or the file from A.Lahiff:
 cd ~/piezo/piezo_web_app/PiezoWebApp/
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Piezo/configuration.ini
This configuration looks like this:
 
 [Logging]
 LogFolderLocation = PATH_TO_LOG_FOLDER
 LoggingLevel = INFO
 
 [Application]
 ApplicationPort = 8888
 K8sUrl = URL_OF_K8S_MASTER_INCLUDING_INGRESS_PORT
 K8sClusterConfigFile = PATH_TO_CONFIG_FILE
 TidyFrequency = 10
 
 [Storage]
 S3Endpoint = URL_OF_S3
 S3BucketName = NAME_OF_DESIGNATED_BUCKET
 S3KeysSecret = NAME_OF_SECRET_CONTAINING_S3_KEYS
 SecretsDir = /etc/secrets/
 TempUrlExpirySeconds = 600
so, for example, if using a Minio server as in [[Piezo_with_Minio|Piezo_with_Minio]], this will need to look like this:
 
 [Logging]
 LogFolderLocation = /tmp
 LoggingLevel = INFO
 
 [Application]
 ApplicationPort = 8888
 K8sUrl = http://10.96.0.1
 K8sClusterConfigFile = /root/.kube/config
 TidyFrequency = 600
  
 [Storage]
 S3Endpoint = http://10.106.29.176
 S3BucketName = piezo
 S3KeysSecret = local-minio
 SecretsDir = /etc/secrets/
 TempUrlExpirySeconds = 600
or, if you are using the ECHO S3 server at STFC directly, then it would look like this:
 
 [Logging]
 LogFolderLocation = /tmp
 LoggingLevel = INFO
 
 [Application]
 ApplicationPort = 8888
 K8sUrl = http://10.96.0.1
 K8sClusterConfigFile = /root/.kube/config
 TidyFrequency = 600
 
 [Storage]
 S3Endpoint = http://10.106.29.176
 S3BucketName = piezo
 S3KeysSecret = local-minio
 SecretsDir = /etc/secrets/
 TempUrlExpirySeconds = 600
Note that we used a longer than default cleanup of 10min instead of 10s, which is better for development...<br/>
After you've created the config file, you need to deploy it on K8s:
 cd ~/piezo/piezo_web_app/PiezoWebApp/
 kubectl create configmap piezo-web-app-config --from-file=configuration.ini
<br/>

=== The Piezo Validation File ===
After that, you need to create the file
 ~/piezo/piezo_web_app/PiezoWebApp/validation_rules.json
which can be based on either the <code>example_validation_rules.json</code> file in the same directory, or the file from A.Lahiff:
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Piezo/validation_rules.json
There are a lot of details in that file, but the most important ones are the docker images for the Piezo and Spark containers, which you should change. ie. replace all instances of alahiff with spamela2, or whatever your docker login is. Then, you can create the file on K8s:
 cd ~/piezo/piezo_web_app/PiezoWebApp/
 kubectl create configmap validation-rules --from-file=validation_rules.json
<br/>

=== Deploying Piezo ===
In order to deploy Piezo, you need two files. Presumably, these could be combined, but the second one was made by A.Lahiff, who found that there were some extra things needed if using a proper cluster (not with Harbour, as advised by Tesela). These two files are:<br/>
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Piezo/piezo-deploy-svc.yaml
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Piezo/piezo-extras.yaml
You will need to update some of the details in these files:<br/>
'''a)''' you need to use the correct docker login, ie. replace <code>spamela2</code> with yours.<br/>
'''b)''' you need to use the correct node-name, ie. replace <code>stank8smaster</code> with whichever node name you want to use. You can list the node names by running <code>kubectl get nodes</code> but I have never tried with one of the worker nodes, I am not sure it matters.<br/>
It is important that the service account name <code>serviceAccountName: spark</code> is very important, since Piezo needs to be able to send spark jobs, and by definition, check jobs on other pods/nodes. This was omitted in the wiki docs of Piezo, because most of the developments/tests were done on fake K8s clusters, which often do not care if a "default" namespace application looks at other pods (ie. less security requirements). But on a real K8s cluster, this is not allowed, and thus the correct service account must be used. Note that the service account "spark" is the one created by the file <code>~/piezo/Kubernetes/spark-rbac.yaml</code>.<br/>
You can deploy these with:
 kubectl create -f piezo-deploy-svc.yaml
wait until the corresponding pod is running...
 kubectl create -f piezo-extras.yaml
Once the pods are running, you should be able to see your Piezo service:
 # kubectl get svc piezo-app-service
 NAME                TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
 piezo-app-service   ClusterIP   10.108.21.5   <none>        8888/TCP   21m
which you can test by running:
 # curl http://10.108.21.5:8888/piezo/
 {"status": "success", "data": {"running": "true"}}
where obviously you need to replace the IP with that of your service.
<br/>

===Getting Job List===
One of the basic commands for Piezo is to get a list of currently running jobs, which can also be done using curl:
 # curl -X GET -H "Content-Type: application/json" -d '{}' http://10.100.205.6:8888/piezo/getjobs
 {"status": "success", "data": {"message": "Found 0 spark jobs", "spark_jobs": {}}}
where obviously you should use the piezo-service IP (you can get it by running <code>kubectl get svc</code>)
<br/>

===Sending a Job===
If using Minio as the S3 server, as explained in [[Piezo_with_Minio|Piezo_with_Minio]], then a simple job execution can be done by running the following commands:
 wget https://raw.githubusercontent.com/ukaea/piezo/2544c9176b5d93b6c0af4103d97674c30a41ab6b/SystemTests/roles/example_scripts/files/pi.py
 ./mc cp pi.py minioname/piezobucket/inputs/
where obviously you should have set up <code>minioname</code> and <code>piezobucket</code> accordingly with the <code>configuration.ini</code> file of piezo. Then, you can create a .json file which includes all your parameters, for example, <code>demo-pi.json</code>:
 wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Piezo/demo-pi.json
Then, you can launch this job as
 curl -X POST -H "Content-Type: application/json" -d@demo-pi.json http://10.100.205.6:8888/piezo/submitjob
get the corresponding job-name using
 curl -X GET -H "Content-Type: application/json" -d '{}' http://10.100.205.6:8888/piezo/getjobs
and follow the log using
 curl -X GET -H "Content-Type: application/json" -d '{}' http://10.100.205.6:8888/piezo/getjobs
Once the job has finished, you can also check the job outputs with:
 ./mc ls myminio/piezobucket/outputs
 ./mc ls myminio/piezobucket/outputs/python-pi-XXXX/
where you should use the appropriate job name.
