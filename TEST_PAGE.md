There is a very nice website that explains DNS and provides a simple test, plus troubleshooting advise:<br/>
[https://unofficial-kubernetes.readthedocs.io/en/latest/concepts/services-networking/dns-pod-service/](https://unofficial-kubernetes.readthedocs.io/en/latest/concepts/services-networking/dns-pod-service/)<br/>
The main idea is that you need to look if there is a DNS pod running on your K8s cluster, should look something like this on your K8s master:

```
# kubectl get pods --namespace=kube-system -l k8s-app=kube-dns
NAME                       READY   STATUS    RESTARTS   AGE
coredns-584795fc57-7f4w9   1/1     Running   0          31m
coredns-584795fc57-c854b   1/1     Running   0          31m
```
So there is a simple `busybox` test you can do to check the DNS behaves as it should. Create the file `busybox.yaml`:

```
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: default
spec:
  containers:
  - name: busybox
    image: busybox:1.28
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
```
And then create a pod for it:

```
kubectl create -f busybox.yaml
```
Once it's running, you should be able to resolve the DNS name using the command:

```
kubectl exec -ti busybox -- nslookup kubernetes.default
```
which should normally give you something like this:

```
 Server:    10.0.0.10
 Address 1: 10.0.0.10
 Name:      kubernetes.default
 Address 1: 10.0.0.1
```
but when trying on my K8s cluster at STFC, I got

```
 Server:    10.96.0.10
 Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
 nslookup: can't resolve 'kubernetes.default'
 command terminated with exit code 1
```
so clearly it failed. I tried troubleshooting with all the advise from that website above, but everything was fine and so could not understand what was wrong. In the end just sent an email to the STFcloud support, Martin Summers and Alex Dibbo dealt with the issue: matilto:cloud-support@gridpp.rl.ac.uk but they need to change the configuration of the cloud VMs and specifically allow for this to be possible. At the moment still waiting for action on their part...<br/>
So, this one was a legitimate issue! I guess if I start challenging the STFC cloud, it means I'm starting to get to grips with K8s ;)
<br/>
<br/>
**Problem resolved!!!**<br/>
It turns out that you do need a specific security rule for K8s clusters. The nodes one the K8s clusters can speak to each others, this was fine already, because A.Lahiff had already configured the security rules for the K8s Master and Nodes, to open the correct TCP ports, which need to be:

```
 Master Nodes:
 TCP     6443*       Kubernetes API Server
 TCP     2379-2380   etcd server client API
 TCP     10250       Kubelet API
 TCP     10251       kube-scheduler
 TCP     10252       kube-controller-manager
 TCP     10255       Read-Only Kubelet API
```
<br/>

```
 Slave Nodes:
 TCP     10250       Kubelet API
 TCP     10255       Read-Only Kubelet API
 TCP     30000-32767 NodePort Services
```
However, this is for the nodes, not for the pods. For the pods, you need the K8s network to be configured correctly. This is done with Flannel (see [[K8s docs|Kub\_docs]]). On their website [https://github.com/coreos/flannel/blob/master/Documentation/troubleshooting.md](https://github.com/coreos/flannel/blob/master/Documentation/troubleshooting.md) they explain that you need to allow the UDP port on the master node to enable sending communications. This is done by editing the STFC cloud security groups `Network->SecurityGroups->KubernetesMaster` and `Network->SecurityGroups->KubernetesNode` and adding the rules with

```
 Direction      Ether   Prot.   Port    Remote-IP
 Ingress        IPv4    UDP     8285    0.0.0.0/0
 Ingress        IPv4    UDP     8472    0.0.0.0/0
```
After doing this, the DNS busybox test worked perfectly:

```
# kubectl exec -ti busybox -- nslookup kubernetes.default
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
Name:      kubernetes.default
Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local
```
Note: more info on [https://github.com/coreos/coreos-kubernetes/blob/master/Documentation/kubernetes-networking.md](https://github.com/coreos/coreos-kubernetes/blob/master/Documentation/kubernetes-networking.md)
