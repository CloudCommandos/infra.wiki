### CephFS
1. Refer to [Setting up CephFS](https://blog.kingj.net/2017/04/15/how-to/using-ceph-fs-persistent-volumes-with-kubernetes-containers/) section on "Generating a new Client Key" to generate CephFS key for the user. The key should only have access to the appropriate folder path.
1. Create the corresponding folder in the CephFS storage. The user will not be able to create pods using CephFS volume if the folder that the user has access rights to doesn't exist.
1. Test mount the new CephFS folder using the new client key and make sure that access rights are as expected.
