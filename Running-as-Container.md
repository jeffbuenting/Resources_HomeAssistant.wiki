# Prerequisites
- Kubernetes Cluster
  - since I am running this on a raspberry pi setup (but any K8s cluster will work): https://github.com/jeffbuenting/Resources_K8s/wiki/rasberry-pi
- shared storage for the cluster
  - In my case I have an external NFS device accessible to all hosts in the cluster
    - https://pimylifeup.com/raspberry-pi-nfs-client/

    - install NFS package   
      ```sudo apt install nfs-common```

    - Discover NFS exports (lists what shares are available via NFS on your storage)   
      ``` showmount --exports _my-server_```

# HomeAssistant on Kubernetes
- https://randombytes.substack.com/p/home-assistant-on-kubernetes-more


# HomeAssistant Servervisord container?
- https://peyanski.com/how-to-install-home-assistant-supervised-official-way/
