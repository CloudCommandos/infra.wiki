### K8s Initial Setup
1. To allow external users to access our K8s cluster, the public IP of the master node must be passed in as extra Subject Alternative Names when the cluster is first initialized for the generation of Api Server certificate to allow access through public IP. E.g. run the following kubeadm init when using Flannel:
```bash
kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=<MasterInternalIpAddress> --apiserver-cert-extra-sans=<MasterPublicIpAddress>
```
  
### K8s Role Based Access Control
1. Refer to [Create K8s Cluster User](https://docs.bitnami.com/kubernetes/how-to/configure-rbac-in-your-kubernetes-cluster/#use-case-1-create-user-with-limited-namespace-access) and create namespace, user account, roles, cluster roles, role bindings, and cluster role bindings where appropriate for the external user.
1. The keys for the new user credential will appear in `/root/.kube/config`, otherwise in `/etc/kubernetes/admin.conf`. Make a copy of the file and delete away contexts and users that are not meant for this external user.
1. If client-certificate and client-key are file references, make sure the relevant files are given to the user as well. Alternatively you can change 'client-certificate' and 'client-key' to 'client-certificate-data' and 'client-key-data' respectively and change their file references to the base64 encoded contents of the files.
1. Make sure that the user has Kubernetes and kubectl installed.
1. Pass the edited config file to the user and place it as `/root/.kube/config` if the user will access our K8s cluster from root user, otherwise place it as `/home/<non-root-user>/.kube/config`. If the user has other K8s cluster that he/she is working on, merge the contents of the files accordingly. 
1. User can switch between the contexts to choose which K8s cluster to access.
  
### CephFS
1. Refer to [Setting up CephFS](https://blog.kingj.net/2017/04/15/how-to/using-ceph-fs-persistent-volumes-with-kubernetes-containers/) section on "Generating a new Client Key" to generate CephFS key for the user. The key should only have access to the appropriate folder path.
1. Create the corresponding folder in the CephFS storage. The user will not be able to create pods using CephFS volume if the folder that the user has access rights to doesn't exist.
1. Test mount the new CephFS folder using the new client key and make sure that access rights are as expected.
