## Installing Minio
Based on A.Lahiff's github, we install a Minio server on the K8s cluster.<br/>
This is not for production!<br/>
We simulate the server as the `/data/` location:

```
mkdir /data
```
which will be mounted inside the Minio server.<br/>
IMPORTANT: If you're running Minio on a real K8s cluster, you need to create the /data directory on all nodes! This will have been done if you have followed [[Kub\_docs|Kub\_docs]] to create the K8s cluster.<br/>
Download example yaml file from A.Lahiff's github and launch the pod:

```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Minio/minio-standalone-deployment.yaml
kubectl create -f minio-standalone-deployment.yaml
```
And then launch the service (to be able to access the Minio's IP):

```
wget https://raw.githubusercontent.com/spamela/ALC_IRIS/master/Minio/minio-standalone-service.yaml
kubectl create -f minio-standalone-service.yaml
```
Then, getting the services should return something like:

```
# kubectl get svc
 NAME                                          TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
 binging-gecko-nginx-ingress-controller        LoadBalancer   10.105.34.70    <pending>     80:31856/TCP,443:30709/TCP   2d20h
 binging-gecko-nginx-ingress-default-backend   ClusterIP      10.105.81.89    <none>        80/TCP                       2d20h
 kubernetes                                    ClusterIP      10.96.0.1       <none>        443/TCP                      2d21h
 minio-service                                 ClusterIP      10.106.29.176   <none>        9000/TCP                     46s
```
Note the IP address for the Minio: `10.106.29.176`

## Creating the secret for the Minio server
Now we need to create a secret that contains the credentials of the Minio server. If you look at the file `minio-standalone-deployment.yaml` you will notice the credentials are:

```
# MinIO access key and secret key
- name: MINIO_ACCESS_KEY
  value: "minio"
- name: MINIO_SECRET_KEY
  value: "minio123"
```
Since secrets are always base64 encrypted, to hide them 'a little bit', we can get the base64 values by running:

```
# echo -n minio | base64
 bWluaW8=
# echo -n minio123 | base64
 bWluaW8xMjM=
```
such that our secret file `minio-secret.yaml` will have the content:

```
apiVersion: v1
kind: Secret
metadata:
 name: local-minio
type: Opaque
data:
 accessKey: bWluaW8=
 secretKey: bWluaW8xMjM=
```
which we apply with:
```
kubectl apply -f minio-secret.yaml
```

## Installing the Minio Client
Finally, we install the Minio Client, which will be used to access the service and upload files to our S3 buckets. First download the Minio executable for linux:

```
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x ./mc
```
and create an environment variable to tell `mc` what the IP of the Minio is:

```
export MC_HOST_piezo=http://minio:minio123@10.106.29.176:9000
```
where, obviously, you need to use the IP of your Minio.<br/>
Now, because we used the name `MC_HOST_piezo`, we need to create an alias with the name `piezo` by running:

```
./mc ls piezo
```
which will create some configuration files. After that, you can create a Minio bucket!
```
./mc mb piezo/piezo
```

## Basic Usage
Once this is done, you can copy stuff on your bucket, like this for example (first downloads a pi-calculation code):

```
wget https://raw.githubusercontent.com/ukaea/piezo/2544c9176b5d93b6c0af4103d97674c30a41ab6b/SystemTests/roles/example_scripts/files/pi.py
./mc cp pi.py piezo/piezo/inputs/
```
