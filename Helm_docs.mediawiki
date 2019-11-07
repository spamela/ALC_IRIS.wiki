Once you have your K8s cluster running, you need some specific set-up to install Helm properly.<br/>
For some reason, the first time I installed a K8s cluster, I did not have any problem and Helm installed fine.<br/>
But after trying again, installing Helm with:

```
snap install --classic helm
helm init
```
and then trying

```
helm ls
```
gave the error:

```
Error: configmaps is forbidden: User "system:serviceaccount:kube-system:default" cannot list resource "configmaps" in API group "" in the namespace "kube-system"
```
<br/>

Found a solution which fixed the problem by running

```
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'      
helm init --service-account tiller --upgrade
```
but I didn't try to understand further. Helm seems to be a bit shaky...<br/>
<br/>


Another solution is to specifically allow Helm its admin privileges, by editing the file `rbac-config.yaml` with content

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tiller
  namespace: kube-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tiller
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: tiller
    namespace: kube-system
```
and then executing

```
kubectl create -f rbac-config.yaml
helm init --service-account tiller --history-max 200
```
after that, `helm ls` seems to work fine...
