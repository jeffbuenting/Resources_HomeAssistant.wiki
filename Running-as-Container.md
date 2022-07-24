# Prerequisites
- Kubernetes Cluster
  - since I am running this on a raspberry pi setup (but any K8s cluster will work): https://github.com/jeffbuenting/Resources_K8s/wiki/rasberry-pi
- shared storage for the cluster
  - In my case I have an external NFS device accessible to all hosts in the cluster
    - https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_file_systems/mounting-nfs-shares_managing-file-systems

    - install NFS package   
      ```yum install nfs-utils```

    - Discover NFS exports (lists what shares are available via NFS on your storage)   
      ``` showmount --exports _my-server_```